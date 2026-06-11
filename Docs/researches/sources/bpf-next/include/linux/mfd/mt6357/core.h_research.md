# Research: sources/bpf-next/include/linux/mfd/mt6357/core.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mt6357/core.h`
- Purpose: MT6357 PMIC IRQ topology description, including top-level interrupt groups, flat IRQ numbering, group base/size macros, and a helper macro to generate group descriptors.
- Important symbols: `enum mt6357_irq_top_status_shift`, `enum mt6357_irq_numbers`, per-group base/bit macros, and `MT6357_TOP_GEN(sp)`.
- Dependencies/integration: `MT6357_TOP_GEN` clearly targets a struct initializer in core IRQ code, using `MTK_PMIC_REG_WIDTH` and per-group `*_TOP_INT_CON0` / `*_TOP_INT_STATUS0` symbols defined elsewhere.
- Risks: heavy token-pasting macro use makes errors hard to diagnose if a group symbol is renamed or missing; the header depends on external register defines not shown here.
- Study notes: this is more abstract than earlier MediaTek core headers. It encodes the IRQ controller layout, not raw register addresses, and is likely consumed by a generic MediaTek PMIC IRQ framework.
