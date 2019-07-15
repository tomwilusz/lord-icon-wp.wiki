Our plugin supports wordpress [Shortcode API](https://codex.wordpress.org/Shortcode_API). This allows you to append interactive icons even outside _Gutenberg_ editor.

Basic example:
```php
[lord-icon icon="1-cloud-outline" animation="morph"][/lord-icon]
```
Supported attributes:
1. **icon** - name of icon file without extension provided in *icons* subdirectory of plugin;
2. **animation** - name of supported animation / mode (hover, click, morph, morph-two-way, loop, auto);
3. **palette** - optional colors replacements for icon (every icons have list of colors, here you can provide new one in hex format with ";" separator);
4. **resize** - enable additional element style with new size;
5. **iconSize** - new icon size (in pixels); our element supports only square icons; 

## New palette
```php
[lord-icon icon="1-cloud-outline" animation="hover" palette="#ff0000;#ff0000"][/lord-icon]
```

## Details
You can find internal details about Shortcode implementation [here](https://github.com/tomwilusz/lord-icon-wp/blob/817e035ff042e14e0afa8939f954dfb4ce4247d6/public/class-wp-lord-icon-public.php#L142) and [here](https://github.com/tomwilusz/lord-icon-wp/blob/817e035ff042e14e0afa8939f954dfb4ce4247d6/public/class-wp-lord-icon-public.php#L38).