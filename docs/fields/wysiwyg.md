---
title: WYSIWYG Editor
---

import Screenshots from '@site/src/components/Screenshots';

The WYSIWYG field creates an editor to enter rich content. You can enter headings, paragraphs, lists, and insert media.

:::tip What is WYSIWYG?

"WYSIWYG" stands for **W**hat **Y**ou **S**ee **I**s **W**hat **Y**ou **G**et, a general term of visual editor, where you see the formatted content as you type.

:::

## Screenshots

<Screenshots name="wysiwyg" col1={[
    ['https://imgur.elightup.com/Y72Bcvw.png', 'The WYSIWYG field interface'],
]} />

## Settings

Besides the [common settings](/field-settings/), this field has the following specific settings, the keys are for use with code:

Name | Key | Description
--- | --- | ---
Save data in the raw format | `raw` | Whether to save content in the raw format without applying `wpautop()`. Can be `true` or `false` (default). Optional.
Editor options | `options` | A list of editor options, [see here](https://developer.wordpress.org/reference/classes/_WP_Editors/parse_settings/).

By default, the plugin uses 2 editor options:

Name | Default Value | Description
--- | --- | ---
`editor_class` | `rwmb-wysiwyg` | Just to make CSS consistent with other fields
`dfw` | `true` | Allow to use "Distraction Free Writing" mode (full-screen mode)

This is a sample field settings array when creating this field with code:

```php
[
    'name'    => 'WYSIWYG / Rich Text Editor',
    'id'      => 'field_id',
    'type'    => 'wysiwyg',
    'raw'     => false,
    'options' => [
        'textarea_rows' => 4,
        'teeny'         => true,
    ],
],
```

## Data

If `raw` is `true`, this field does not add paragraph tags to the content. Otherwise, it saves the value after applying the `wpautop` function.

Meta Box also filters the HTML before it saves the value:

- Administrators and editors (users with the `unfiltered_html` capability) can save any HTML, including scripts and iframes. This is the same rule as the post content.
- For other users, Meta Box removes scripts, iframes and other HTML that is not allowed in the post content.

To let other users save scripts or embed videos, [disable sanitization](/sanitization/#bypass-the-sanitization).

## Template usage

**Displaying the content:**

```php
<h2>Content</h2>
<?php rwmb_the_value( 'my_field_id' ) ?>
```

:::warning Content formatting

Note that the helper function doesn't format the value of this field nor run shortcodes in the content. In case you want to make it behaves similar to the post content (e.g. format and shortcodes), use this code:

```php
global $wp_embed;
$value = rwmb_meta( 'my_field_id' );
$value = do_shortcode( wpautop( $wp_embed->autoembed( $value ) ) );
echo $value;
```

:::

## Filters

### `rwmb_wysiwyg_settings`

This filter is used to change the options for the editor (which is passed by `$field['option']`) and is applied to all `wysiwyg` fields.

This filter accepts 1 param - an array of editor settings.
