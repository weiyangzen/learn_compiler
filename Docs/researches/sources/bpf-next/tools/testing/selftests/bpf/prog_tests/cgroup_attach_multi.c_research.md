# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_multi.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/cgroup_attach_multi.c`
Purpose: comprehensive test of multi-attach, override, replace, effective-program query, and detach behavior for cgroup skb programs across a cgroup hierarchy.

Important symbols/configuration: `prog_load_cnt()` builds programs that update a global array map plus cgroup/percpu-cgroup-storage before returning a configurable verdict. The main test sets up five nested cgroups, attaches seven programs with different flags, validates effective execution sums by pinging, exercises `bpf_prog_query()`, `BPF_F_QUERY_EFFECTIVE`, `ENOSPC`, program replacement with `bpf_prog_attach_opts()`, and targeted detach.

Dependencies/integration: raw instruction assembly, cgroup storage map creation, hierarchy helpers, and shell `ping`.

Risks: dense state machine with many branches; failures can stem from attach ordering rules, query semantics, or storage side effects. `map_fd` is static and reused across calls.

Study notes: the accumulated bitmask sums (`1 + 2 + 8 + 32`, etc.) are the main oracle for which effective programs ran after each hierarchy change.
