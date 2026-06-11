# Research: sources/bpf-next/drivers/video/fbdev/via/viamode.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/viamode.c`
Purpose: mode database and chipset-specific register initialization tables used during modeset. Important symbols: large `struct io_reg` arrays such as `CN700_ModeXregs`, `CX700_ModeXregs`, `CLE266_ModeXregs`; resolution patch table `res_patch_table`; legacy VGA-like `VPIT`; main mode arrays `viafb_modes[]` and `viafb_rb_modes[]`; lookup helpers `viafb_get_best_mode()` / `viafb_get_best_rb_mode()`. Dependencies/integration: consumed by mode selection in `viafbdev.c` and mode programming elsewhere; headers/macros from `share.h` encode the register indices. Risks/study notes: data tables mix hardware init defaults with panel/power settings; there is an apparent declaration/export mismatch around `VX800_ModeXregs` versus `VX855_ModeXregs` in the visible subset, worth checking in the full tree.
