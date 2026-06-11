# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_extern.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_extern.c`
Tests `__kconfig` extern resolution and dead-code elimination around missing symbols/helpers. `handle_sys_enter()` reads many weak and strong kernel config externs into globals and conditionally references an invalid helper only behind `CONFIG_MISSING`; the main integration role is libbpf extern relocation correctness.
