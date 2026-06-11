# Research: sources/bpf-next/drivers/video/vgastate.c

Source group: `group-003506-4a19b10dfa4e`
Grouped report: `Docs/researches/groups/group-003506-4a19b10dfa4e_research.md`

## `sources/bpf-next/drivers/video/vgastate.c`
- Purpose: reusable VGA mode/font/text/cmap save-and-restore library.
- Important symbols/config: internal `struct regstate`; public `save_vga()` and `restore_vga()`; helpers for text planes, palette, and mode registers; uses `struct vgastate` flags such as `VGA_SAVE_MODE`, `VGA_SAVE_FONTS`, `VGA_SAVE_CMAP`.
- Dependencies: VGA register access helpers, fb/ioremap APIs, vmalloc for saved planes/cmap/register blocks.
- Integration role: lets VGA-based fb drivers preserve existing console/text mode state on open and restore it on release or handoff.
- Risks: behavior is register-layout sensitive; font/text save paths assume classic VGA plane organization and memory windows; allocation failures leave no partial recovery beyond cleanup.
- Study notes: text save/restore temporarily reprograms sequencer/graphics regs to access different planes; `restore_vga()` restores mode before fonts/cmap.
