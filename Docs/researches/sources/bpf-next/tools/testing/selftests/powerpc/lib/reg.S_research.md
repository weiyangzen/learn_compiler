# Research: sources/bpf-next/tools/testing/selftests/powerpc/lib/reg.S

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/lib/reg.S`
Purpose: actual assembly implementations for bulk register save/load helpers declared in `reg.h`. Important symbols are `load_gpr`, `store_gpr`, `store_fpr`, `loadvsx`, and `storevsx`, all using fixed layout buffers. Integration is shared library support for state-validation tests; study notes are the strict buffer layout contracts and large amount of handwritten register movement.
