# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_dmm_tiler.h

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_dmm_tiler.h`
Public tiler API and address-layout constants for tiled GEM users. It defines formats, `tiler_block`, orientation/access-mode bit encodings, view bases, and exported helpers for pin/reserve/address/stride/size/alignment plus `gem2fmt()` and `validfmt()`. Depends on `omap_drv.h` and `tcm.h`; integration role is to expose DMM-backed tiled memory services to framebuffer/GEM code. Study note: the orientation encoding comments are especially important for understanding framebuffer rotation handling.
