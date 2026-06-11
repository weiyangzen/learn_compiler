# Research: sources/bpf-next/drivers/mfd/qcom-pm8xxx.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/qcom-pm8xxx.c`
- Purpose: core IRQ/MFD driver for older Qualcomm SSBI PMICs (`pm8058`, `pm8921`, `pm8821`) implemented as a platform device on top of an SSBI parent.
- Important symbols/config: `struct pm_irq_chip` owns regmap, custom IRQ domain, chip-specific handler/config bytes, and a flexible `config[]`; `pm8xxx_data` vs `pm8821_data` select different IRQ handlers and irq_chip implementations; SSBI register macros encode two very different interrupt controller layouts.
- Dependencies: platform driver, SSBI regmap ops (`ssbi_reg_read/write`), IRQ-domain core, OF child population.
- Integration role: probe builds a regmap over the parent SSBI bus, reads hardware revision registers, allocates an IRQ domain with one Linux IRQ per PMIC IRQ, installs a top-level IRQ handler, and populates OF children beneath the PMIC node.
- Risks: interrupt handling is completely custom and register-layout-sensitive; wrong compatible data gives the wrong demux path; all type/mask programming is maintained in software in `chip->config[]`, so mismatches between cached state and hardware can break wake/trigger behavior.
- Study notes: `pm8xxx_irq_set_type()` writes PMIC-specific config bytes rather than using regmap-irq; `pm8821` is handled separately because its interrupt topology is per-master/per-block rather than root/master/block selection like the older chips.
