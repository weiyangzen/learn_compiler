# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_cgrp_local_storage.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/percpu_alloc_cgrp_local_storage.c`
Purpose: same percpu-kptr lifecycle theme, but using cgroup local storage instead of array map storage. `cgrp` is a `BPF_MAP_TYPE_CGRP_STORAGE` holding `struct elem`; programs allocate via `bpf_cgrp_storage_get(task->cgroups->dfl_cgrp, ...)`, fill CPU0, then summarize across `nr_cpus`. Integration role is to verify percpu kptrs interact correctly with local-storage ownership.
