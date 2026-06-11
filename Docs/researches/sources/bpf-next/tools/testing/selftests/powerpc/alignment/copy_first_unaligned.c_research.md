# Research: sources/bpf-next/tools/testing/selftests/powerpc/alignment/copy_first_unaligned.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/alignment/copy_first_unaligned.c`
Purpose: verify that `copy_first` faults with `SIGBUS` when the target is not 128-byte aligned. Important symbols are `expected_instruction`, `instruction_mask`, the SIGBUS handler that inspects the faulting PC, and the cacheline-aligned test buffer offset by `+1`. Integration depends on `instructions.h` exposing the raw `copy_first` instruction and on the common harness; the key study point is instruction-level validation via masked opcode matching rather than just “did a signal happen”.
