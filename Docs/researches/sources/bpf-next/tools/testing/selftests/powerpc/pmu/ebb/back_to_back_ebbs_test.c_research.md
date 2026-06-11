# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/back_to_back_ebbs_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/back_to_back_ebbs_test.c`
Tests nested/back-to-back EBB delivery by using a very small `sample_period` so PMC1 overflows again while still inside the EBB handler; after `NUMBER_OF_EBBS`, the handler leaves counters frozen to break the loop. Integration is through `ebb.c` helpers and trace logging; study note is that the test explicitly exercises handler-exit reentry semantics.
