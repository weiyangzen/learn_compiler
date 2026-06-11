# Research: sources/bpf-next/arch/x86/include/asm/xen/events.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/asm/xen/events.h`
Purpose: thin Xen event-channel/IPI helper header for x86. Important symbols: `enum ipi_vector`, `xen_irqs_disabled()`, `xchg_xen_ulong`, `xen_support_evtchn_rebind()`, globals `xen_have_vector_callback` and `xen_percpu_upcall`. Dependencies/integration: depends on Xen domain helpers from `<xen/xen.h>` and x86 IRQ flag helpers; used by Xen interrupt/event delivery code. Risks/study notes: `xen_support_evtchn_rebind()` embeds HVM-vs-PV policy, so callers must not assume rebind support on HVM without vector callbacks.
