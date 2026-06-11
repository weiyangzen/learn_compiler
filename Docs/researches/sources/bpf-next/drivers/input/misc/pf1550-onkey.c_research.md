# Research: sources/bpf-next/drivers/input/misc/pf1550-onkey.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/pf1550-onkey.c`
- Purpose: PF1550 PMIC ONKEY driver, mapping several ONKEY duration interrupts into a single `KEY_POWER` input stream and handling suspend wake behavior.
- Important symbols/config: `PF1550_ONKEY_IRQ_NR` fixed at 6, `struct onkey_drv_data`, IRQ classification in `pf1550_onkey_irq_handler()`, optional `nxp,disable-key-power` property that clears hardware reset behavior.
- Dependencies: Parent PF1550 regmap/data, platform IRQ enumeration, input core, PM sleep ops.
- Integration role: `probe()` obtains parent PF1550 context, optionally disables PMIC power-off/reset behavior, allocates the input device, requests all six ONKEY-related IRQs, and registers the device. Suspend either masks interrupts in PMIC registers or enables IRQ wake depending on wakeup capability.
- Risks: IRQ handler determines the interrupt type by repeatedly calling `platform_get_irq()` and comparing numbers on every interrupt; functional but inefficient and tightly coupled to platform IRQ ordering. All long-duration IRQs are collapsed to “pressed” and only `PUSHI` maps to release.
- Study notes: The PMIC appears to emit separate IRQs for different hold lengths; Linux reduces them to one logical power key. The `disable-key-power` path changes platform power behavior, not just input semantics.
