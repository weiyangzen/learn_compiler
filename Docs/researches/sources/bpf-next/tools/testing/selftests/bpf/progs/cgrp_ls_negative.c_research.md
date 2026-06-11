# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_negative.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/cgrp_ls_negative.c`
Negative local-storage program attempting `bpf_cgrp_storage_get()` on a `task_struct *` cast to `struct cgroup *`. Role is verifier rejection for invalid owner types.
