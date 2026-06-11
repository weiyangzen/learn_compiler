# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/ksym_race.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/ksym_race.c`
Purpose: minimal race/unload test for percpu `__ksym` access. It dereferences `bpf_testmod_ksym_percpu` through `bpf_this_cpu_ptr()` and returns the integer. Risk focus is external symbol lifetime rather than internal logic.
