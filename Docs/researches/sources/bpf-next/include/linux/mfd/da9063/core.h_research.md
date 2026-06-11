# Research: sources/bpf-next/include/linux/mfd/da9063/core.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/da9063/core.h`
- Purpose: shared core header for Dialog DA9063/DA9063L PMIC MFD support.
- Important symbols: module name strings for child drivers, chip ID and variant-code enums, logical IRQ enum `da9063_irqs`, and `struct da9063` carrying device identity, regmap, IRQ base/chip IRQ, flags, and `use_sw_pm`.
- Dependencies/integration: depends on interrupts and `da9063/registers.h` for the raw register ABI. Exported `da9063_device_init()` and `da9063_irq_init()` are the visible core bring-up hooks.
- Risks: this header exposes a broad logical IRQ list but not the actual register definitions, so consistency depends on the companion registers header and regmap-IRQ setup. `flags` and `use_sw_pm` imply policy is partly runtime-configurable; misuse could alter system power semantics.
- Study notes: the clearest architectural clue is the fixed set of child-driver names, which shows how this PMIC is decomposed inside the MFD framework.
