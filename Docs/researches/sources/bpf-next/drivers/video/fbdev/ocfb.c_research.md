# Research: sources/bpf-next/drivers/video/fbdev/ocfb.c

Source group: `group-003489-6908c2cf5a43`
Grouped report: `Docs/researches/groups/group-003489-6908c2cf5a43_research.md`

## `sources/bpf-next/drivers/video/fbdev/ocfb.c`
- Purpose: platform fbdev driver for the OpenCores VGA/LCD 2.0 controller, using a DMA-coherent framebuffer and direct register programming.
- Important symbols/config: register offsets `OCFB_*`, control bits `OCFB_CTRL_*`, `struct ocfb_dev`; setup path `ocfb_setupfb()`, format init `ocfb_init_var()` / `ocfb_init_fix()`, palette handler `ocfb_setcolreg()`, platform probe/remove, OF match `"opencores,ocfb"`, boot/module `mode_option`.
- Dependencies: platform device/OF resource mapping, DMA coherent allocation, fb mode lookup via `fb_find_mode()`, endian-aware MMIO access via `ioread32/ioread32be`.
- Integration role: a straightforward SoC framebuffer: allocate RAM, program timing registers from `fb_var_screeninfo`, register fb device, and expose only basic I/O plus colormap ops.
- Risks: no `fb_check_var` path is visible, so mode safety depends largely on `fb_find_mode()` and initial format setup; endian detection writes/readbacks `OCFB_VBARA`; probe allocates framebuffer size strictly from visible resolution with no virtual panning room.
- Study notes: `ocfb_setupfb()` is the whole hardware programming story; `little_endian` reflects bus/register endianness, not framebuffer pixel layout; pseudocolor is only enabled for non-grayscale 8bpp.
