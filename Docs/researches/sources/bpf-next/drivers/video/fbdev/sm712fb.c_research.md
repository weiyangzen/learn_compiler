# Research: sources/bpf-next/drivers/video/fbdev/sm712fb.c

Source group: `group-003502-0472b9b15f9a`
Grouped report: `Docs/researches/groups/group-003502-0472b9b15f9a_research.md`

## `sources/bpf-next/drivers/video/fbdev/sm712fb.c`
- Purpose: PCI fbdev driver for Silicon Motion SM710/712/720 family, built around static register-image mode programming (`vgamode[]`), software read/write paths, palette handling, suspend/resume, and per-chip MMIO layout differences.
- Important symbols/configuration: `struct smtcfb_info` owns PCI device state, mapped regions, mode geometry, and a 17-entry pseudo-palette; `smtcfb_var`/`smtcfb_fix` are startup defaults; `vesa_mode_table[]` maps boot option strings like `0x317` to width/height/depth; `vgamode[]` is the hardware timing database encoded as full register blocks.
- Dependencies: PCI, aperture conflict removal, fbdev core, raw port I/O (`outb_p/inb_p`) for some setup/VRAM probing, and the helpers/macros from `sm712.h`.
- Integration role: probe enables PCI, reserves BAR0, maps MMIO/framebuffer, detects chip-specific layout, probes VRAM size, chooses resolution from boot option or platform-default logic, maps framebuffer memory, clears it, then registers a single fbdev instance. `smtcfb_ops` uses generic IOMEM draw/mmap helpers but overrides read/write for endian-aware CPU access.
- Risks: mode selection is table-driven and only as complete as `vgamode[]`; unsupported combinations silently fall back via `smtc_check_var()`/defaults. VRAM probing assumes SM712 has 4 MiB and notes earlier 2 MiB variants may fail. `smtc_unmap_smem()` adjusts `screen_base` for SM720 before `iounmap()`, so address arithmetic must remain consistent with probe-time mapping. Global `smtc_regbaseaddress` again implies non-reentrant single-device semantics.
- Study notes: `sm7xx_set_timing()` writes most VGA sequencer/CRTC state from precomputed tables but skips a few sensitive SR/CR registers to avoid side effects. `smtcfb_setmode()` is where fbdev color fields and line length are synchronized with the chosen bpp before the hardware timing block is programmed.
