# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/Makefile

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/Makefile`
Top-level PMU build orchestrator: builds core binaries plus subdirectories `ebb`, `sampling_tests`, and `event_code_tests`, wires extra shared sources (`event.c`, `lib.c`, `utils.c`, `harness.c`), forces `count_*` loop tests to `-m64`, and overrides run/install/clean recursion. Its integration role is significant because many PMU tests rely on shared helpers and out-of-tree sub-builds.
