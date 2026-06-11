# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_tp_btf.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_tp_btf.c`
TP-BTF entry/exit hooks using cgroup local storage to create/delete/recreate values and verify they persist consistently across paired syscall enter/exit for a target task. Outputs are `enter_cnt`, `exit_cnt`, and `mismatch_cnt`; role is per-cgroup storage lifetime/order validation.
