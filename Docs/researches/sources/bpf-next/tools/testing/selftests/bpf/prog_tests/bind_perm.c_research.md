# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bind_perm.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bind_perm.c`
- Purpose: tests cgroup bind permission enforcement for privileged ports using BPF cgroup hooks.
- Important symbols: `create_netns()`, `try_bind()`, `test_bind_perm()`. The test toggles `CAP_NET_BIND_SERVICE` and attempts binds on ports `110` and `111`.
- Dependencies/config: requires network namespace creation, cgroup join via `test__join_cgroup("/bind_perm")`, capability helpers from `cap_helpers.h`, and `bind_perm.skel.h`.
- Integration role: confirms BPF bind hooks can deny privileged bind attempts when process capabilities are reduced, for both IPv4 and IPv6.
- Risks/study notes: environment-sensitive. Namespace setup, cgroup support, and capability mutation all need to work. Port choice is deliberate: `110` is privileged, `111` is not.
