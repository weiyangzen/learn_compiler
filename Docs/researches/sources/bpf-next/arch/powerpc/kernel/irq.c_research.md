# Research: sources/bpf-next/arch/powerpc/kernel/irq.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/irq.c`
Purpose: generic arch IRQ support shared across PPC variants: per-CPU stats exposure, hardirq/softirq stack switching, top-level IRQ dispatch, and CPU selection for IRQ affinity.

Important symbols/configuration: `arch_show_interrupts()` and `arch_irq_stat_cpu()` format `/proc/interrupts` and `/proc/stat` data; `__do_irq()` fetches IRQ via static call `ppc_get_irq`, optionally re-enables hard IRQs, and dispatches with `generic_handle_irq`; `__do_IRQ()` switches to `hardirq_ctx`; `init_IRQ()` wires platform callbacks and optional vmapped IRQ stacks. `CONFIG_SOFTIRQ_ON_OWN_STACK`, `CONFIG_VMAP_STACK`, `CONFIG_SMP`, and feature flags for HMI/doorbell/watchdog alter behavior.

Dependencies/integration: uses `ppc_md.get_irq/init_IRQ`, tracing hooks, `irq_stat`, per-CPU stack arrays, and assembly entry `DEFINE_INTERRUPT_HANDLER_ASYNC(do_IRQ)`.

Risks: stack-switch inline asm must preserve ABI/clobbers exactly; incorrect `ppc_get_irq` wiring breaks all interrupt delivery; duplicate `"LOC"` labels in `arch_show_interrupts()` represent two different timer counters and may be easy to misread.

Study notes: the static-call indirection is the platform hook worth remembering; read `__do_IRQ()` only after understanding how per-CPU hardirq stacks are provisioned.
