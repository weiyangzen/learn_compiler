# Research: sources/bpf-next/drivers/video/fbdev/valkyriefb.h

Source group: `group-003504-be84511ceb70`
Grouped report: `Docs/researches/groups/group-003504-be84511ceb70_research.md`

## `sources/bpf-next/drivers/video/fbdev/valkyriefb.h`
- Purpose: Hardware layout and static mode table definitions for `valkyriefb`.
- Important symbols/configuration: `VALKYRIE_REG_PADSIZE` changes register struct packing by architecture; `struct cmap_regs`, `struct vpreg`, `struct valkyrie_regs` model MMIO layout; `struct valkyrie_regvals` stores register preset data; `valkyrie_reg_init[]` maps `VMODE_*` indices to supported presets.
- Dependencies: `VMODE_MAX` and mode numbering come from `macmodes.h`; `valkyriefb.c` consumes these tables directly.
- Integration role: Acts as the static hardware description for `valkyriefb.c`, especially the `pitch[]`, mode register value, and clock parameter tuples used during validation and modeset.
- Risks: This header contains actual data definitions, not just declarations, so it assumes single-compilation-unit inclusion; unsupported mode/depth combinations are represented as `pitch[...] == 0`, so callers must validate carefully.
- Study notes: The key mapping is `video mode` -> `valkyrie_reg_init[vmode - 1]` -> register preset/pitch requirement. Non-`CONFIG_MAC` builds gain extra 1024x768 presets (modes 14/15/17).
