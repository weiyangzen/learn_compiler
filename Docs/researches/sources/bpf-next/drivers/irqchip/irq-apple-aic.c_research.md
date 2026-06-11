# Research: sources/bpf-next/drivers/irqchip/irq-apple-aic.c

Source group: `group-002056-2a40ce57cf47`
Grouped report: `Docs/researches/groups/group-002056-2a40ce57cf47_research.md`

## `sources/bpf-next/drivers/irqchip/irq-apple-aic.c`
- Purpose: large Apple AIC irqchip covering AIC v1/v2/v3 hardware IRQs, per-CPU FIQ sources, software-multiplexed IPIs, affinity, and KVM/vGIC maintenance integration.
- Important symbols: `struct aic_irq_chip`, `struct aic_info`, `aic_handle_irq()`, `aic_handle_fiq()`, `aic_irq_domain_translate()/alloc()`, `aic_init_smp()`, `aic_init_cpu()`, `aic_of_ic_init()`.
- Dependencies/integration: deeply tied to ARM64 exception handling, Apple implementation-defined sysregs, `ipi_mux`, cpuhp, DT binding `apple-aic.h`, and optional KVM VGIC wiring.
- Behavior notes: hardware IRQs and FIQs share one main domain distinguished by encoded hwirq type fields; AICv1 uses MMIO event/IPI registers, newer versions use separate die-strided blocks plus a second event mapping; fast IPI support is selected by compatible data and static keys.
- Risks/study notes: this file mixes top-level IRQ handling, FIQ decoding, timer/PMU special cases, CPU-affinity discovery, and EL1/EL2 remapping logic, so privilege mode assumptions are critical; some unsupported FIQ sources are merely detected and forcibly masked.
