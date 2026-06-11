# Research: sources/bpf-next/include/linux/time_namespace.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/time_namespace.h`
- Purpose: time namespace object model and offset-application helpers.
- Important symbols: `struct timens_offsets`, `struct time_namespace`, globals `init_time_ns`/`init_user_ns`, lifecycle APIs `copy_time_ns()`, `free_time_ns()`, `timens_on_fork()`, proc offset APIs, inline offset helpers for monotonic/boottime and `timens_ktime_to_host()`, VDSO hooks `timens_commit()`/`find_timens_vvar_page()`.
- Dependencies: sched/nsproxy/ns_common/user namespaces, `timespec64`, cleanup helpers, optional VDSO page support.
- Integration role: per-namespace clock offsets are attached via `nsproxy`; readers and proc controls use these helpers to translate between namespace-visible and host times.
- Risks/study notes: `frozen_offsets` documents an important one-way state transition once tasks join; disabled-config behavior rejects `CLONE_NEWTIME` with `-EINVAL` while otherwise passing through old namespaces.
