# Research: sources/bpf-next/include/linux/mfd/mt6358/core.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6358/core.h`
Purpose: shared IRQ topology definitions for the MT6358 PMIC family.

Important symbols/configuration: `struct irq_top_t` describes one interrupt top block: hardware IRQ base, number of interrupt registers, enable/status register bases and per-register stride shifts, plus the bit position in the top-level status register. `struct pmic_irq_data` packages the whole PMIC IRQ layout, with software enable/cache arrays and a pointer to the per-top descriptors. `enum mt6358_irq_top_status_shift` names the top-level interrupt groups. `enum mt6358_irq_numbers` assigns flattened hardware IRQ numbers, with explicit gaps for register-bank boundaries. The `MT6358_IRQ_*_BASE` and `MT6358_IRQ_*_BITS` macros derive group spans, and `MT6358_TOP_GEN(sp)` auto-builds an `irq_top_t` initializer from register/macro naming conventions.

Dependencies: this header assumes register names from `mt6358/registers.h` and `MTK_PMIC_REG_WIDTH` from shared PMIC code. It also uses `bool`.

Integration role: it is the metadata layer that lets a common IRQ driver translate top-level PMIC status registers into nested Linux IRQs.

Risks: the design is macro-coupled to exact symbol naming. Explicit numbering gaps mean callers must not assume dense IRQ IDs. The hardcoded `en_reg_shift = 0x6` and `sta_reg_shift = 0x2` encode register spacing assumptions.

Study notes: the IRQ namespace is partitioned by hardware block, not by driver subsystem. Reading the `*_BASE` and `*_BITS` macros is the fastest way to see how the interrupt banks are packed.
