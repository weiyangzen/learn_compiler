# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_willing_child_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_willing_child_test.c`
Companion test where the child prepares its own handler and enables global EBB delivery before the parent opens the event on its behalf, then spins until it receives EBBs. This validates cross-process event ownership plus child-side handler execution.
