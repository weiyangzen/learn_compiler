# Research: sources/bpf-next/drivers/mfd/rc5t583-irq.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/rc5t583-irq.c`
- Purpose: interrupt-controller companion for the Ricoh RC5T583 PMIC, translating PMIC interrupt status/mask registers into nested Linux IRQs.
- Important symbols/config: register address arrays (`irq_en_add`, `irq_mon_add`, `irq_clr_add`, `gpedge_add`), per-IRQ metadata table `rc5t583_irqs[]`, and `rc5t583_irq_chip` implementing mask/unmask/type/wake/bus-lock hooks.
- Dependencies: RC5T583 core helpers such as `rc5t583_read/write()` and struct fields from `<linux/mfd/rc5t583.h>`, plus nested IRQ support.
- Integration role: `rc5t583_irq_init()` zeros mask/edge registers, clears latched interrupts, attaches this irq_chip to a contiguous `irq_base` range, and requests a threaded parent IRQ; handler reads master status, pulls per-group status, clears latch registers, merges GPIO rise/fall groups, and invokes `handle_nested_irq()` for enabled children.
- Risks: `group_irq_en` usage is hard to reason about from this file alone because mask/unmask index it with `grp_index` while dispatch indexes with `master_bit`; that deserves cross-checking against the struct definition; only GPIO IRQs support edge configuration here, everything else rejects `irq_set_type()`.
- Study notes: RTC status bits are remapped into a different bit layout before dispatch, which is easy to miss if debugging only raw hardware registers.
