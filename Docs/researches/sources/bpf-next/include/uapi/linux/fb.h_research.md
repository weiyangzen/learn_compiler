# Research: sources/bpf-next/include/uapi/linux/fb.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fb.h`
- Purpose: classic framebuffer UAPI for ioctls, screen mode description, colormap/image/cursor structs, blanking, sync/vmode constants, and hardware capability identifiers.
- Important symbols: `FBIO*` ioctls, `fb_fix_screeninfo`, `fb_var_screeninfo`, `fb_bitfield`, `fb_cmap`, `fb_vblank`, `fb_image`, `fb_cursor`, many `FB_TYPE_*`, `FB_VISUAL_*`, `FB_ACCEL_*`, and activation/sync/vmode constants.
- Dependencies/integration/risk: includes `<linux/types.h>`, `<linux/i2c.h>`, `<linux/vesa.h>`; struct layout mixes fixed-width types with native `unsigned long`, so cross-arch ABI handling matters. The header is expansive and legacy-heavy; many accelerator IDs are historical.
