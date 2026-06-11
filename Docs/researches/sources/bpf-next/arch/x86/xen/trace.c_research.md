# Research: sources/bpf-next/arch/x86/xen/trace.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/trace.c`
Purpose: tracepoint support glue for Xen hypercalls.
Key pieces: builds `xen_hypercall_names[]` from `<asm/xen-hypercalls.h>` and exposes them to `trace/events/xen.h` by defining `CREATE_TRACE_POINTS`.
Integration/risk/study: small file but ABI-sensitive because hypercall-number-to-name mapping must stay aligned with Xen header numbering.
