# Research: sources/bpf-next/arch/x86/xen/smp.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/smp.c`
Purpose: common Xen SMP interrupt plumbing for reschedule, call-function, single-call, and debug IPIs.
Key pieces: per-CPU `xen_common_irq` holders; init/free routines `xen_smp_intr_init()`/`xen_smp_intr_free()`; send helpers mapping Linux SMP calls onto Xen vectors; ISR shims call generic Linux handlers and bump IRQ stats.
Integration/risk/study: depends on Xen event-channel IRQ binding APIs and Linux SMP/IPI infrastructure; notable behavior is yield-on-stolen-vcpu in `xen_smp_send_call_function_ipi()`, and vector coverage is intentionally partial in `xen_map_vector()`.
