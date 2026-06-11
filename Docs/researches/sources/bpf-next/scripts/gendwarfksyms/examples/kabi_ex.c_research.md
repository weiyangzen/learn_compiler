# Research: sources/bpf-next/scripts/gendwarfksyms/examples/kabi_ex.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/examples/kabi_ex.c`
- Purpose: concrete translation unit that instantiates the example types from `kabi_ex.h` so DWARF and exported-variable type information exist for testing.
- Important symbols: global objects `e0`, `e1`, `ex0a`…`ex5b`, `ex6a`.
- Dependencies/integration: intended to be compiled and then analyzed by `gendwarfksyms --stable`, as described in the paired header comments.
- Risks/study notes: there is almost no logic here; it is purely fixture material for exercising the stable-kABI machinery.
