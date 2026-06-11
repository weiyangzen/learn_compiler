# Research: sources/bpf-next/include/linux/mfd/mt6359/core.h

Source group: `group-003778-5b01db94337c`
Grouped report: `Docs/researches/groups/group-003778-5b01db94337c_research.md`

## `sources/bpf-next/include/linux/mfd/mt6359/core.h`
Purpose: IRQ topology definitions for MT6359-family PMICs, analogous to MT6358 but with a different interrupt numbering layout.

Important symbols/configuration: `enum mt6359_irq_top_status_shift` names the top-level interrupt blocks; notably `MT6359_AUD_TOP = 7`, leaving a gap in the numbering. `enum mt6359_irq_numbers` defines the flattened PMIC hardware IRQ space, again with explicit numeric jumps. The `MT6359_IRQ_*_BASE` and `MT6359_IRQ_*_BITS` macros compute per-top ranges. `MT6359_TOP_GEN(sp)` builds per-top IRQ descriptors using a shared naming convention and `MTK_PMIC_REG_WIDTH`.

Dependencies: register names come from `mt6359/registers.h`; the macro also assumes the `struct irq_top_t` shape defined elsewhere in the PMIC MFD stack.

Integration role: provides the chip-specific IRQ geometry needed by the common MediaTek PMIC IRQ framework.

Risks: IRQ numbering is sparse and begins effectively at `1` for buck IRQs, so code must not assume zero-based dense hardware numbering. The macro contract is brittle: a renamed register symbol or changed stride breaks generation.

Study notes: the top-level shape matches MT6358 conceptually, but the actual IRQ population differs, especially in buck/LDO rails and the exact sparse numbering points.
