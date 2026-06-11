# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/map_excl.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_excl.c`
Purpose: map-access exclusivity test scaffold. Both programs update the same array map `excl_map`; the expected allow/deny distinction is encoded externally by how the selftest loads/attaches them, not by local code. Study note: this file alone does not explain the policy; it just provides two named call sites.
