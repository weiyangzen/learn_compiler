# Research: sources/bpf-next/include/linux/mfd/mt6397/core.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6397/core.h`
Purpose: common MFD core definitions for older MediaTek PMICs and the shared chip container used across multiple families.

Important symbols/configuration: `enum chip_id` covers MT6323/6328/6331/6332/6357/6358/6359/6366/6391/6397, so this header spans more than one exact chip. `enum mt6397_irq_numbers` defines a flat 32-source legacy interrupt space. `struct mt6397_chip` is the central runtime object: device/regmap pointers, PM notifier, parent IRQ, IRQ domain, lock, interrupt masks/status arrays, top-level register arrays, detected chip ID, and a generic `irq_data` pointer. The prototypes `mt6358_irq_init()` and `mt6397_irq_init()` show that newer and older IRQ models are both hung off this shared core.

Dependencies: includes mutex and notifier APIs; relies on external definitions for `struct device`, `struct regmap`, and `struct irq_domain`.

Integration role: this is the glue object passed among MediaTek MFD subdrivers. It centralizes shared state and allows family-specific IRQ implementations to coexist.

Risks: `void *irq_data` is intentionally generic but weakly typed. The same struct serving many chip families increases the chance of feature checks depending on `chip_id` elsewhere. Fixed-size interrupt arrays encode hardware layout assumptions into the core ABI.

Study notes: this header is the family hub. The newer `mt6358`/`mt6359` headers specialize IRQ layout, but they still fit into this common `mt6397_chip` ownership model.
