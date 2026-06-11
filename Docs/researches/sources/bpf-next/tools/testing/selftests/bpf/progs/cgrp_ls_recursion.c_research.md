# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_recursion.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_recursion.c`
Tests recursion/safe reentry around cgroup local-storage updates using two maps (`map_a`, `map_b`) and both default cgroup and cgroup1 lookup paths. Integration role is ensuring internal storage-update hooks don’t recurse incorrectly when storage is touched from tracing hooks.
