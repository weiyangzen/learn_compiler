# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/busy_loop.S

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/busy_loop.S`
A hand-written workload that saves/restores many GPRs, spins briefly, verifies register integrity, trashes registers, reloads saved values, and returns success/failure. It is the common “do work while checking userspace register preservation” primitive for many EBB tests.
