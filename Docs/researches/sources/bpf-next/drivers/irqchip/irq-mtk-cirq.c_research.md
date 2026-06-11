# Research: sources/bpf-next/drivers/irqchip/irq-mtk-cirq.c

Source group: `group-002060-a92738cd75a7`
Grouped report: `Docs/researches/groups/group-002060-a92738cd75a7_research.md`

## `sources/bpf-next/drivers/irqchip/irq-mtk-cirq.c`
- Purpose: MediaTek CIRQ controller used as a low-power interrupt recorder/forwarder above a parent GIC domain.
- Important symbols: register-offset tables `mtk_cirq_regoffs_v1/v2`, `mtk_cirq_mask/unmask/set_type`, `mtk_cirq_domain_translate/alloc`, suspend/resume syscore callbacks.
- Dependencies/integration: hierarchical OF-only domain, global `cirq_data`, parent types delegated to GIC, suspend path enables edge-only recording and resume flushes recorded interrupts back upward.
- Risks: singleton global instance; suspend logic deliberately preserves interrupts that become pending between `arch_suspend_disable_irqs()` and its own callback, which is subtle and easy to regress; type programming directly twiddles local polarity/sense then calls parent `irq_set_type`.
- Study notes: this controller is more about suspend-time interrupt capture than regular active-mode routing.
