# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/multi_ebb_procs_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/multi_ebb_procs_test.c`
Starts four child processes all running the basic cycle-count EBB test on one CPU for 10 seconds, then signals them to stop and checks they all survived. The study note is that it stresses PMU context switching across multiple EBB-enabled processes rather than event arithmetic.
