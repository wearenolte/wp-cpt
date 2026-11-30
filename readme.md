# [Custom Post Types](https://github.com/moxie-lean/wp-cpt)

> This library will allow you to create more easily custom post types for wordpress without too much effort.

## Installation

The easiest way to install this package is by using composer from your
terminal:

```bash
composer require wearenolte/wp-cpt
```

Or by adding the following lines on your `composer.json` file

```json
"require": {
  "wearenolte/wp-cpt": "dev-master"
}
```

This will download the file from the [packagist site](https://packagist.org/packages/wearenolte/wp-cpt) 
and the latest version located on master branch of the repository. 

After that you can need to include the `autoload.php` file in order to
be able to autoload the class during the object creation.

```php
include '/vendor/autoload.php';
```

Then you only need to create a new `Cpt` object with the required params
for your custom post type, if you are using the library in a theme you
might need to add the function in the `init` action as an example: 

```php
add_action( 'init', function() {
    $testimonials = new \Lean\Cpt([
        'singular' => 'Testimonial',
        'plural' => 'Testimonials',
        'post_type' => 'testimonials',
        'slug' => 'testimonial',
    ]);
    $testimonials->init();
});
```

The example above allow you to create a new testimonial post type on
your theme.

## Taxonomies

Use the `taxonomies` option to attach taxonomies to the custom post type.
A value without options attaches an existing taxonomy (for example
`category` or `post_tag`), a value with options registers a new taxonomy
with default labels built from the `singular` and `plural` names:

```php
add_action( 'init', function() {
    $books = new \Lean\Cpt([
        'singular' => 'Book',
        'plural' => 'Books',
        'post_type' => 'book',
        'slug' => 'book',
        'taxonomies' => [
            'category',
            'genre' => [
                'singular' => 'Genre',
                'plural' => 'Genres',
                'slug' => 'book-genre',
                // Optional, overwrites the default labels.
                'labels' => [],
                // Optional, overwrites the arguments sent to register_taxonomy.
                'args' => [ 'hierarchical' => true ],
            ],
        ],
    ]);
    $books->init();
});
```

Taxonomies can also be added before calling `init()` with
`$books->add_taxonomy( 'genre', [ 'singular' => 'Genre', 'plural' => 'Genres' ] )`.
A taxonomy that already exists is only attached to the post type and its
options are ignored, so the same taxonomy can be shared between post types.
