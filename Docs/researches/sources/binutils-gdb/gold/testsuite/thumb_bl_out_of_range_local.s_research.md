# Research: sources/binutils-gdb/gold/testsuite/thumb_bl_out_of_range_local.s

Source group: `group-000449-b62f7925a08d`
Grouped report: `Docs/researches/groups/group-000449-b62f7925a08d_research.md`

## `sources/binutils-gdb/gold/testsuite/thumb_bl_out_of_range_local.s`
- Purpose: same out-of-range Thumb `bl` case, but with local labels as branch targets.
- Symbols/config: local `.Lbackward_target` / `.Lforward_target`, alignment/mode-switch scaffolding. Integration: ensures stub logic also handles local symbols. Risk/study: local-symbol handling can differ in linker relaxation code paths.
