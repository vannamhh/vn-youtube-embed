# VN YouTube Embed

A WordPress plugin that shows a thumbnail in place of a YouTube video and loads the player only when a visitor clicks it, for site owners who want lighter pages.

## Features

- `[vn_youtube]` shortcode that accepts a video ID or a YouTube link, including Shorts.
- **VN YouTube Embed** element for the UX Builder in the [Flatsome](https://uxthemes.com/) theme.
- Saves thumbnails in the uploads folder. If a thumbnail cannot be saved, the YouTube address is used.
- Plays the video in place or in a lightbox.
- `[vn_youtube_button]` shortcode for buttons that play part of a video, with a start and end time.
- Ordinary links and other HTML elements can also play part of a video.
- Removes expired thumbnails once a week.

## Requirements

- WordPress 5.0 or later
- PHP 7.4 or later
- Flatsome, only for the UX Builder element

## Installation

1. Download this repository and place it in `wp-content/plugins/vn-youtube-embed`.
2. Activate **VN YouTube Embed** from the Plugins screen.

## Usage

### Video

```
[vn_youtube id="VIDEO_ID"]
[vn_youtube id="https://youtu.be/VIDEO_ID" lightbox="true"]
[vn_youtube id="VIDEO_ID" width="640px" height="360"]
```

| Attribute | Default | Description |
| --- | --- | --- |
| `id` | | Video ID or YouTube link. Required. |
| `quality` | `maxresdefault` | Thumbnail size: `maxresdefault`, `sddefault`, `hqdefault` or `mqdefault`. Not every video has `maxresdefault`. |
| `custom_thumbnail` | | Address of your own thumbnail image. |
| `width` | `100%` | Width with a CSS unit, such as `640px`. |
| `height` | | Height. A number without a unit is read as pixels. The default is a 16:9 frame. |
| `autoplay` | `true` | Start playing after the click. |
| `lazy_load` | `true` | Load the thumbnail lazily. |
| `lightbox` | plugin setting | Open the video in a lightbox. |
| `class` | | Extra CSS classes, separated by spaces. |

`[youtube_embed]` is an alias of `[vn_youtube]`.

### Buttons

```
[vn_youtube_button video_id="VIDEO_ID" start="30" end="60" label="Watch the demo"]
```

The button plays the segment in the first player on the page that has the same video. If there is none, it opens a lightbox.

| Attribute | Default | Description |
| --- | --- | --- |
| `video_id` | | Video ID. Links are not accepted here. |
| `start` | `0` | Start time in seconds. |
| `end` | | End time in seconds. Leave empty to play to the end. |
| `label` | from the times | Button text. |
| `icon` | `play` | `play`, `pause`, `forward`, `backward`, `replay` or `stop`. |
| `style` | `primary` | `primary`, `secondary`, `outline` or `link`. |
| `size` | `medium` | `small`, `medium` or `large`. |
| `class` | | One extra CSS class. |
| `autoplay` | `true` | Start playing after the click. |

`[youtube_control_button]` is an alias of `[vn_youtube_button]`.

### Links and other elements

A link plays a segment when its address contains the video ID. This works in page builders that only let you edit the link:

```html
<a href="#play?video=VIDEO_ID&start=30&end=60">Watch the demo</a>
```

Any other element can use data attributes:

```html
<div data-vn-youtube-control="VIDEO_ID" data-start="30" data-end="60">Watch the demo</div>
```

Both need the plugin's script, which loads on every page of the site.

### Settings

Go to **Settings > YouTube Embed** to set how many days thumbnails are kept, whether videos open in a lightbox by default, and which play button is shown.

The thumbnail quality, lazy loading and autoplay settings on that screen do not change existing embeds in this version. Set them on each shortcode or element instead. The UX Builder element also has its own lightbox option, which ignores the default setting.

### JavaScript

`window.vnYouTubeEmbedInstance` provides `playSegment( playerId, start, end )` and `openLightboxWithSegment( videoId, start, end, autoplay )`. A `vnYouTubeLoaded` event fires on the player element after a visitor clicks it and the video is loaded in place.

## Changelog

The version number has not changed since 1.1.0, so the later changes are listed as unreleased.

### Unreleased

- Add `[vn_youtube_button]`, and links and data attributes that play part of a video.
- Fix the YouTube-style play button, which was not displayed.

### 1.1.0

- Add the lightbox, with a default setting and a shortcode attribute.

### 1.0.0

- Initial release.

## Author

Hoang Nam (https://github.com/vannamhh)

## License

GPL-2.0-or-later. See [LICENSE](LICENSE).
