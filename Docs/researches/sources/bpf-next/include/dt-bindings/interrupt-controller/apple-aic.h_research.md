# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/apple-aic.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/apple-aic.h`
Purpose: small Apple AIC binding header. It includes [`irq.h`](#) semantics via `<dt-bindings/interrupt-controller/irq.h>`, defines interrupt class selectors `AIC_IRQ`/`AIC_FIQ`, and per-CPU local source IDs for hypervisor/guest timers and PMU events. Integration role is DT interrupt specifiers for Apple AIC-based systems. Risks/study notes: only the AIC-specific cells are defined here; trigger flags still come from `irq.h`.
