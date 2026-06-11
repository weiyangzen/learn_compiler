# Research: sources/bpf-next/tools/testing/selftests/powerpc/alignment/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/alignment/Makefile`
Purpose: build the alignment-handler selftests `copy_first_unaligned` and `alignment_handler`. It includes shared build rules and explicitly adds `../harness.c` and `../utils.c` as prerequisites. Integration role is simple: this directory is a small two-binary suite layered on the common powerpc harness.
