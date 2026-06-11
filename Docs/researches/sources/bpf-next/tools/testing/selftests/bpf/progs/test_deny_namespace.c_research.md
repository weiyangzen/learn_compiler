# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_deny_namespace.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_deny_namespace.c`
Sleepable LSM program for `userns_create` that denies unprivileged namespace creation. Key symbols are the minimal `cred` mirror with `preserve_access_index`, `kernel_cap_t`, `CAP_SYS_ADMIN`, and return of `-EPERM` when the effective capability bit is absent. It integrates as a policy-style LSM selftest; the important study point is that existing nonzero `ret` short-circuits to preserve earlier hook decisions.
