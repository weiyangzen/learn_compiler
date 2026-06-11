# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_restricted.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_helper_restricted.c`
- Purpose: confirms certain helpers are disallowed in tracing-style program types.
- Important symbols/config: `bpf_ktime_get_coarse_ns` is rejected in kprobe/tracepoint/perf_event/raw_tracepoint; `bpf_spin_lock` is similarly rejected, using `map_spin_lock` to obtain a valid lock-bearing map value first.
- Dependencies/integration: depends on array map with embedded `struct bpf_spin_lock`.
- Risks/study notes: negative coverage isolates program-type helper whitelist enforcement, not argument checking. Useful quick reference for “tracing progs cannot use bpf_spin_lock yet”.
