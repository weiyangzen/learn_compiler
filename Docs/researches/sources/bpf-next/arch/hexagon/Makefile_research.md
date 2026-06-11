# Research: sources/bpf-next/arch/hexagon/Makefile

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/hexagon/Makefile`
Defines Hexagon compiler/linker flags: `-G0`, `-fno-short-enums`, `-mlong-calls`, arch-version flags, fixed thread-info register `r19`, and an LLVM workaround disabling HexagonConstExtenders before Clang 19.1. This is ABI/toolchain relevant: it hardcodes calling/codegen assumptions used elsewhere.
