# Research: sources/bpf-next/drivers/video/fbdev/core/softcursor.c

Source group: `group-003483-a824dd77208f`
Grouped report: `Docs/researches/groups/group-003483-a824dd77208f_research.md`

## `sources/bpf-next/drivers/video/fbdev/core/softcursor.c`
- Purpose: generic software cursor fallback for fbdev consoles when hardware cursor support is absent or fails.
- Important symbols: `soft_cursor()` builds a temporary `fb_image` buffer in `par->cursor_src`, applies cursor `ROP_XOR` or `ROP_COPY` against the provided mask, pads into the device pixmap buffer, and calls `fb_imageblit`.
- Dependencies/integration: invoked from rotation backends after `fbops->fb_cursor` failure; uses `fb_get_buffer_offset()` and `fb_pad_aligned_buffer()`, and stores persistent scratch state in `fbcon_par`.
- Risks: allocation is `GFP_ATOMIC` and failure returns `-ENOMEM`, effectively skipping cursor update; relies on `info->state == FBINFO_STATE_RUNNING`; buffer resizing path must stay consistent with `cursor->image` dimensions.
- Study notes: small file, but important for understanding why cursor rendering still works on minimal drivers.
