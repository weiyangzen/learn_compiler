# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/no_handler_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/no_handler_test.c`
Verifies sane behavior with an enabled EBB event but `EBBHR == 0`: after overflow, it expects PMU freeze and `PMAO` set in `MMCR0`, with no jump to address zero. It is a narrow but important safety test for missing-handler cases.
