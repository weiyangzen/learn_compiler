# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_post_bind.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sock_post_bind.c`
- Purpose: tests `BPF_CGROUP_INET4/6_POST_BIND` programs using raw instruction arrays, including attach-type rejection, bind rejection, and bind retry behavior.
- Important symbols/configuration: `tests[]` encodes allow/deny policies by source IP/port; `bind_sock()` performs the actual bind and optional retry on a second port; `run_test()` loads raw programs, attaches them, and maps results to expected enums.
- Dependencies: raw BPF instruction macros, libbpf load/attach, `cgroup_helpers.h`, `netns_new/netns_free`, and standard bind/socket syscalls.
- Integration role: low-level coverage for post-bind policy enforcement and for verifying that rejection of one bind does not necessarily poison a later retry.
- Risks: raw instruction maintenance burden is high; result handling mixes attach failures and runtime `EPERM` paths, so debugging requires separating verifier, attach, and bind phases.
- Study notes: the retry cases are the most behaviorally interesting because they verify policy evaluation occurs per bind attempt, not per socket lifetime.
