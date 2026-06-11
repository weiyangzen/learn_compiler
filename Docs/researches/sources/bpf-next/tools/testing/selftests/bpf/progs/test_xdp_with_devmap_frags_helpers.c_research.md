# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_frags_helpers.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_with_devmap_frags_helpers.c`
Purpose: minimal devmap program set with fragment-aware attach section coverage. Important symbols: `dm_ports` (`BPF_MAP_TYPE_DEVMAP`), `xdp_dummy_dm`, `xdp_dummy_dm_frags`. Integration role: validates devmap entry programs and `xdp.frags/devmap` section acceptance. Risks/study: pure attach-type coverage; no redirect logic here.
