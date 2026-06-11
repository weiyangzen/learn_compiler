# Research: sources/bcc/libbpf-tools/oomkill.bpf.c

Source group: `group-000067-e53338f5d387`
Grouped report: `Docs/researches/groups/group-000067-e53338f5d387_research.md`

## `sources/bcc/libbpf-tools/oomkill.bpf.c`
- **Purpose:** Small kprobe-based eBPF producer for OOM kill events.
- **Important symbols/configuration:** Hooks `oom_kill_process`, allocates `struct data_t` from the shared buffer helper, records triggering PID/comm, chosen victim TGID/comm, and `totalpages`, then submits the event.
- **Dependencies/integration/risks:** Depends on `compat.bpf.h` buffer helpers and ABI from `oomkill.h`. Integration is direct and simple. Risks are kernel-structure dependence on `struct oom_control` fields and lack of any fallback attachment strategy beyond the single kprobe.
