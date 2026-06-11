# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/vsx_asm.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/vsx_asm.h`
Purpose: VSX load/store helpers for test code. Important routines are `load_vsx` and `store_vsx`, which move `vs20`-`vs31` using `lxvd2x/stxvd2x`. Integration is with VSX state tests and lower-level helpers; risk is dependence on VSX-capable toolchains and hardware.
