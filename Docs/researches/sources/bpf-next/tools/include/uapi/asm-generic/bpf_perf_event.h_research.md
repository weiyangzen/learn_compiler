# Research: sources/bpf-next/tools/include/uapi/asm-generic/bpf_perf_event.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm-generic/bpf_perf_event.h`
- Purpose: generic userspace BPF perf-event ABI typedef.
- Important symbols: `typedef struct pt_regs bpf_user_pt_regs_t;`
- Dependencies: `<linux/ptrace.h>` for `struct pt_regs`.
- Integration role: gives BPF tooling an arch-neutral alias for userspace register snapshots.
- Risks/study notes: layout comes entirely from the included kernel ptrace definition; this header just re-exports it.
