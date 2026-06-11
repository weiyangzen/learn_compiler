# Research: sources/bpf-next/drivers/gpu/drm/ast/ast_vbios.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/ast/ast_vbios.c`
- Purpose: AST mode database and selector that maps DRM display modes onto AST VBIOS timing entries.
- Important symbols: many `static const struct ast_vbios_enhtable` arrays keyed by resolution; `res_table*` groups by capability (`wuxga`, `fullhd`, `wsxga_p`, base); `ast_vbios_find_mode()` picks the best refresh not exceeding requested refresh while filtering sync polarity mismatches.
- Dependencies: `ast_drv.h` for device capability booleans like `support_wuxga`; `ast_vbios.h`; DRM mode refresh helper.
- Integration role: provides hardware-native timing entries for AST chips instead of synthesizing arbitrary timings.
- Risks: only modes present in tables are selectable; refresh choice is “highest <= requested” rather than exact-match-first by all timing attributes; sync-flag filtering is asymmetric and table-dependent.
- Study notes: capability booleans gate which resolution families are searchable before falling back to the basic 4:3 table set.
