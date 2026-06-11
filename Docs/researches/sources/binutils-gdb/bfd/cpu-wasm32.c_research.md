# Research: sources/binutils-gdb/bfd/cpu-wasm32.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-wasm32.c`
- Purpose: registers the WebAssembly 32-bit target.
- Important symbols/deps: macro `N(...)` creates `bfd_arch_wasm32` descriptors; exports `bfd_wasm32_arch` and also defines `arch_info_struct[]` containing what appears to be the same machine again.
- Integration/risk/study: the exported root points at another identical default node, which is unusual compared with other CPU files; this is a good study point before refactoring target enumeration.
