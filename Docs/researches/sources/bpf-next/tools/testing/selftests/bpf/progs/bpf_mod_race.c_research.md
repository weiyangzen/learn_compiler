# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_mod_race.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_mod_race.c`
Race reproducer for module-lifetime vs BTF/kfunc acquisition: configurable blocking in `widen_race`, state tracking with `bpf_blocking`, and observation of `btf_try_get_module` through `res_try_get_module`. Integration role is validating `try_get_module_live` style fixes under module init/free races.
