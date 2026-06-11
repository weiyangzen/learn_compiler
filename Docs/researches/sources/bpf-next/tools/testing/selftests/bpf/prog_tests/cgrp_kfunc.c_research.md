# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgrp_kfunc.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgrp_kfunc.c`
- Purpose: validates cgroup kfunc success and failure paths. `run_success_test()` attaches named programs from `cgrp_kfunc_success` and uses cgroup create/remove as trigger; `test_cgrp_from_id_ns()` additionally checks cgroup namespace behavior with `fork()`, `unshare(CLONE_NEWCGROUP)`, and `bpf_prog_test_run_opts()`.
- Dependencies/integration: depends on `cgrp_kfunc_success.skel.h`, `cgrp_kfunc_failure.skel.h`, libbpf program lookup/attach, and cgroup helpers. Risks/study notes: namespace test has multiple moving parts (`pipe`, child exit, delayed cgroup cleanup); the success matrix is driven by `success_tests[]`, so program-name stability matters.
