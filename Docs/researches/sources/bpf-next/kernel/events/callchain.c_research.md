# Research: sources/bpf-next/kernel/events/callchain.c

Source group: `group-003912-97e9e4931747`
Grouped report: `Docs/researches/groups/group-003912-97e9e4931747_research.md`

## `sources/bpf-next/kernel/events/callchain.c`
- Purpose: manages perf callchain buffer allocation, recursion-safe per-CPU entry access, user/kernel stack collection hooks, and sysctl limits.
- Important symbols/config: weak arch hooks `perf_callchain_kernel()`/`perf_callchain_user()`; buffer lifecycle via `get_callchain_buffers()`/`put_callchain_buffers()`; sampling path `get_perf_callchain()`; tunables `sysctl_perf_event_max_stack` and `sysctl_perf_event_max_contexts_per_stack`.
- Dependencies/integration: uses RCU-published manually allocated per-CPU buffers (NMI-safe), recursion-context helpers, user/kernel mode checks, optional uretprobe trampoline fixup under `CONFIG_UPROBES`, and sysctl registration with `core_initcall`.
- Risks/study notes: buffer sizing is derived from mutable sysctls, but writes are blocked while events are active (`-EBUSY`); `crosstask` explicitly excludes pure user-stack capture; returned entries remain shared per-CPU scratch space, so callers must consume them promptly and respect recursion rules.
