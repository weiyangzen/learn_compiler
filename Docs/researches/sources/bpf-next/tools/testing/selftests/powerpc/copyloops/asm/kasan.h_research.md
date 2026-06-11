# Research: sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/kasan.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/copyloops/asm/kasan.h`
Purpose: empty KASAN header shim for the copyloop assembly builds. It lets sources include kernel headers without pulling real KASAN logic. Study note: symbol/behavior assumptions must instead be handled by local macros elsewhere.
