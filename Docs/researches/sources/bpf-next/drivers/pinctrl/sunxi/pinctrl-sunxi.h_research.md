# Research: sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi.h

Source group: `group-003065-3c3ffc6a1039`
Grouped report: `Docs/researches/groups/group-003065-3c3ffc6a1039_research.md`

## `sources/bpf-next/drivers/pinctrl/sunxi/pinctrl-sunxi.h`
- Purpose: shared ABI/header for sunXi pinctrl drivers, defining register layout constants, descriptor structures, helper macros for pin/function table declaration, and inline IRQ/group register calculators.
- Important symbols/configuration: bank base constants (`PA_BASE`..`PN_BASE`), layout sizes/offsets (`BANK_MEM_SIZE`, `D1_*`, IRQ register bases), controller flags (`SUNXI_PINCTRL_NEW_REG_LAYOUT`, `SUNXI_PINCTRL_ELEVEN_BANKS`, variant mask), bias-voltage mode enum, descriptor structs (`sunxi_desc_function`, `sunxi_desc_pin`, `sunxi_pinctrl_desc`), runtime state struct `sunxi_pinctrl`, and table-building macros (`SUNXI_PIN`, `SUNXI_FUNCTION`, `SUNXI_FUNCTION_IRQ_BANK`).
- Dependencies: kernel pinctrl types, `struct regulator`, `struct irq_domain`, and platform-device APIs indirectly through declarations.
- Integration role: SoC-specific source files populate `sunxi_pinctrl_desc` and use the macros to declare mux/function capabilities; the generic `.c` file consumes these descriptors and the inline register helpers.
- Risks: `struct sunxi_pinctrl` hardcodes `regulators[11]`, matching `SUNXI_PINCTRL_MAX_BANKS`; any descriptor/flag mismatch around bank numbering would be easy to get wrong. Inline register math is central to correctness, especially with remapped IRQ banks and Bank K’s special offset.
- Study notes: the header cleanly separates static SoC description from runtime state. `irq_bank_map` support shows some SoCs expose logical IRQ banks in a different hardware order.
