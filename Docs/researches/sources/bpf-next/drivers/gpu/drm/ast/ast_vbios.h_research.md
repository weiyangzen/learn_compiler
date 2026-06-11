# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_vbios.h

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_vbios.h`
- Purpose: public AST VBIOS mode-table definitions, flags, and clock indices.
- Important symbols: mode flags like `WideScreenMode`, `NHSync`/`PVSync`, `AST2500PreCatchCRT`; clock IDs `VCLK25_175` through `VCLK118_25`; `struct ast_vbios_enhtable`; `AST_VBIOS_INVALID_MODE`; `ast_vbios_mode_is_valid()`.
- Dependencies: basic kernel types; forward declarations for `ast_device` and `drm_display_mode`.
- Integration role: shared schema for the table data in `ast_vbios.c` and whatever consumes selected entries for register programming.
- Risks: `AST_VBIOS_INVALID_MODE` initializes 12 fields for a 13-field struct, relying on trailing zero-fill; clock IDs are hardware-specific enums, not actual frequencies.
- Study notes: the inline validity test only checks `ht`, `vt`, and `refresh_rate`, so sentinel termination depends on zeroed core geometry fields.
