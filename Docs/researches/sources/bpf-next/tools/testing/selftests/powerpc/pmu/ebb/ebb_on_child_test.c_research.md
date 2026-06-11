# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_child_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb_on_child_test.c`
Shows that a parent can create/enable an EBB event for a child that does not enable EBB delivery itself; the child merely proves PMU access remains possible by writing PMC1 and exits cleanly without taking EBBs. The role is a minimal cross-process ownership test.
