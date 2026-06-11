# Research: sources/bpf-next/drivers/video/cmdline.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/cmdline.c`
Purpose: common parser/storage for `video=` kernel command-line options used by fbdev/DRM-style display drivers. It records either named options (`video=<name>:...`) or a global option string, and exposes lookup helpers.

Important symbols/config: `video_options[FB_MAX]`, `video_option`, `video_of_only`, `video_get_options()`, `__video_get_options()`, and `video_setup()` registered via `__setup("video=", ...)`. `video_of_only` gates non-OF consumers when `video=ofonly` is present.

Dependencies/integration role: depends only on boot command-line setup infrastructure and the public `video/cmdline.h` API. Drivers call the exported helpers later; this file does not interpret option contents beyond storing strings and matching prefixes.

Risks/study notes: named options are limited to `FB_MAX` entries and additional ones are silently dropped once the array is full. Lookup returns the last matching named option seen, otherwise the global option. There is intentionally very little syntax validation here.
