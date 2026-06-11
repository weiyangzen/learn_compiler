# Research: sources/bpf-next/arch/mips/alchemy/common/irq.c

Source group: `group-000767-59a67cc5fc3a`
Grouped report: `Docs/researches/groups/group-000767-59a67cc5fc3a_research.md`

## `sources/bpf-next/arch/mips/alchemy/common/irq.c`
Purpose: Alchemy SoC interrupt-controller support for Au1000/Au1x00 families and Au1300 GPIC, including init, irq_chip ops, chained dispatch, and suspend/resume state save.

Important symbols/configuration: `struct alchemy_irqmap` drives per-SoC default IRQ type/priority tables; `au1x_ic{0,1}_*` implement IC0/IC1 mask/ack/unmask; `au1x_ic_settype()` programs `IC_CFG{0,1,2}` and binds `handle_edge_irq`/`handle_level_irq`; Au1300 uses `au1300_gpic_*`, `au1300_pinfunc_to_{gpio,dev}()`, `au1300_set_irq_priority()`, and `alchemy_gpic_init_irq()`.

Dependencies: heavy reliance on Alchemy MMIO register macros from `au1000.h`/`gpio-au1300.h`, generic Linux IRQ core (`irq_chip`, chained handlers, `generic_handle_irq`), MIPS CPU IRQ init, and syscore PM hooks.

Integration role: `arch_init_irq()` selects the correct controller implementation by `alchemy_get_cputype()`, wires controller request lines onto `MIPS_CPU_IRQ_BASE + 2..5`, and `plat_irq_dispatch()` routes raw CP0 pending bits into Linux IRQ numbers.

Risks: many handlers assume exact IRQ-base arithmetic and 32-source banks; `__ffs()` dispatch handles only the highest-priority pending bit per request read; `au1x_ic*_ack()` clears both edges and explicitly notes simultaneous-edge ambiguity; wake support on IC1 is limited to GPIO 0-7.

Study notes: compare legacy IC0/IC1 path vs Au1300 GPIC path; pay attention to PM save arrays (`alchemy_gpic_pmdata`) and to the distinction between internal Au1300 sources and multifunction GPIO-routed sources.
