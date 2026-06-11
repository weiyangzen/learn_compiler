# Research: sources/bpf-next/drivers/gpu/drm/radeon/clearstate_evergreen.h

Source group: `group-001775-db5efca7d102`
Grouped report: `Docs/researches/groups/group-001775-db5efca7d102_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/clearstate_evergreen.h`
- Encodes Evergreen-family default clear-state tables and section descriptors, structurally similar to Cayman but with Evergreen register coverage and defaults.
- Main symbols are `SECT_CONTEXT_def_1` through `_7`, `SECT_CLEAR_def_1`, `SECT_CTRLCONST_def_1`, and the assembled descriptor arrays `SECT_CONTEXT_defs`, `SECT_CLEAR_defs`, `SECT_CTRLCONST_defs`, ending in `evergreen_cs_data`.
- Dependencies are implicit `u32` typing plus the descriptor structs/enums; unlike Cayman, this file as shown does not explicitly include `clearstate_defs.h`, so inclusion order matters.
- Integration role is family-specific state metadata for Evergreen command/state management, especially around context register reset values, clear sections, and control constants.
- Risks are the same table-driven ones seen elsewhere, plus inclusion fragility because the file relies on external type/struct definitions being available before parsing.
- Study note: Evergreen and Cayman expose the same three section categories, which suggests a stable consumer API even as the actual register maps evolve.
