# Research: sources/bpf-next/arch/powerpc/platforms/pseries/of_helpers.c

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/of_helpers.c`
- Purpose: small OF utility helpers for pSeries path parsing and DRC-info cell decoding.
- Important symbols/config: `pseries_of_derive_parent()`, `of_read_drc_info_cell()`.
- Dependencies: OF core string/u32 iteration helpers, `struct of_drc_info`.
- Integration role: supports DLPAR/device-tree update code elsewhere by deriving parent nodes from full paths and parsing encoded DRC descriptor arrays.
- Risks: `pseries_of_derive_parent()` returns `ERR_PTR()` on invalid root/path cases and allocates a temporary substring for non-root parents; callers must handle error pointers and reference counts correctly.
- Study notes: `of_read_drc_info_cell()` walks a mixed string/u32 encoded property format and advances `*curval` in place, so callers can iterate entries sequentially.
