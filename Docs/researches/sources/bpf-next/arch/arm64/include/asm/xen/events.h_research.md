# Research: sources/bpf-next/arch/arm64/include/asm/xen/events.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/xen/events.h`
Purpose: arm64 Xen event/IPI hooks.

Important symbols/configuration: `enum ipi_vector` placeholder range, `xen_irqs_disabled()`, `xchg_xen_ulong()`, `xen_support_evtchn_rebind()`.

Dependencies/integration: wraps generic Xen logic with arm64 register/atomic helpers.

Risks/study notes: event-channel rebind is declared always supported here, so higher layers assume that capability unconditionally.
