# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/ebb.c`
Core EBB support library: owns global `ebb_state`, sample-period accounting, handler setup (`setup_ebb_handler`), EBB reset flows, PMU freeze/unfreeze, PMC read/write helpers, child-process test scaffolding, SIGILL trapping, and human-readable state dumps. This file is the central integration layer for the whole EBB suite; study focus should be on the reset sequence (`MMCR0`/`BESCR`), count accumulation logic, and how child tests distinguish expected enable failures.
