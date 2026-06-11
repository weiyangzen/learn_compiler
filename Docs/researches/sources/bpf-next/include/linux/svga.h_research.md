# Research: sources/bpf-next/include/linux/svga.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/svga.h`
- Purpose: common SVGA/VGA framebuffer helper interface for register programming, timing setup, tile ops, PLL calculation, and framebuffer format matching.
- Important symbols/config: `vga_regset`, `svga_fb_format`, `svga_timing_regs`, `svga_pll`; inline helpers `svga_wattr()`, `svga_wseq_mask()`, `svga_wcrt_mask()`, `svga_primary_device()`. Terminator constants (`VGA_REGSET_END`, `SVGA_FORMAT_END`) support table-driven register/format lists.
- Dependencies/integration: depends on PCI, VGA register helpers, and fbdev types. Actual implementations are elsewhere; drivers call these helpers to program CRT/SEQ regs, validate timings, and support tiled text acceleration/cursors.
- Risks/study notes: this is hardware-facing code with many table-driven assumptions; bad reg tables or timing parameters can program invalid VGA state. `svga_primary_device()` treats `PCI_COMMAND_IO` as the primary-device signal, so callers should verify that matches their hardware model.
