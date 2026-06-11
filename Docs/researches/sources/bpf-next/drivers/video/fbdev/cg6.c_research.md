# Research: sources/bpf-next/drivers/video/fbdev/cg6.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/cg6.c`
- SBus/OpenFirmware fbdev driver for Sun CG6/GX/TGX hardware with hardware acceleration for fill/copy/mono image blit in addition to standard palette, blanking, mmap, and ioctl support.
- Key symbols: register-block structs for FBC/THC/TEC/Brooktree; `cg6_sync()` polling engine idle; accelerated ops `cg6_fillrect()`, `cg6_copyarea()`, `cg6_imageblit()`; initialization helpers `cg6_bt_init()` and `cg6_chip_init()`; mmap table `cg6_mmap_map[]`. It depends on `sbuslib.h`, OF mappings, and direct command programming of the frame buffer controller.
- Risks/study notes: synchronization is polling-based and `cg6_sync()` always returns success even if the loop expires; accelerated paths assume 8-bit pseudocolor hardware mode; `cg6_pan_display()` is not real panning and only resets graphics state/hides the cursor.
