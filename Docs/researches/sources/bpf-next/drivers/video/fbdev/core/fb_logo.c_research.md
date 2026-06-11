# Research: sources/bpf-next/drivers/video/fbdev/core/fb_logo.c

Source group: `group-003482-16b20b8a5e95`
Grouped report: `Docs/researches/groups/group-003482-16b20b8a5e95_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/fb_logo.c`
Purpose: boot-logo selection, palette setup, optional rotation, centering, and repeated blitting for fbcon startup visuals. Important symbols/config: global `fb_logo` state, `fb_prepare_logo()`, `fb_show_logo()`, `fb_set_logocmap()`, true/directcolor palette builders, and rotation helpers; behavior is conditioned by `fb_logo_count`, `fb_center_logo`, and optionally `CONFIG_FB_LOGO_EXTRA`. Dependencies/integration: uses linux logo assets, fbdev colormap APIs, `fb_imageblit`, and console rotation constants. Risks: global mutable state means behavior is subsystem-wide, not per-device; pseudo-palette replacement is temporary and easy to misuse; and some early-return conditions are surprising (`info->fbops->owner` suppresses display). Study notes: separate “prepare metadata/palette strategy” from “actually blit possibly rotated data.”
