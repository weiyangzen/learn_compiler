# Research: sources/bpf-next/tools/perf/util/bpf_skel/bperf_leader.bpf.c

Source group: `group-004547-8057b20b40e5`
Grouped report: `Docs/researches/groups/group-004547-8057b20b40e5_research.md`

## `sources/bpf-next/tools/perf/util/bpf_skel/bperf_leader.bpf.c`
- Purpose: shared leader BPF program that reads shared perf events on each `sched_switch` and stores a per-CPU delta.
- Important symbols/config: maps `events`, `prev_readings`, `diff_readings`; single program `on_switch`.
- Dependencies/integration: loaded/pinned/reused by `bpf_counter.c`; follower programs reuse `diff_readings`.
- Risks: only one reading slot per CPU (`key=0` in percpu arrays) so logic assumes one metric per leader instance; read failures silently skip updates.
- Study notes: this file is intentionally minimal; all sharing semantics are built around the link and pinned map IDs managed in userspace.
