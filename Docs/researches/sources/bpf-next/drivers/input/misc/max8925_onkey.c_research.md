# Research: sources/bpf-next/drivers/input/misc/max8925_onkey.c

Source group: `group-002023-ad2c623c066b`
Grouped report: `Docs/researches/groups/group-002023-ad2c623c066b_research.md`

## `sources/bpf-next/drivers/input/misc/max8925_onkey.c`
- Purpose: Power-key driver for the MAX8925 PMIC, turning PMIC press/release IRQs into `KEY_POWER` events and re-enabling hard reset handling.
- Important symbols/config: Status bit `SW_INPUT`, hard-reset bit `HARDRESET_EN`, per-device `struct max8925_onkey_info`, and a single threaded IRQ handler for both press and release.
- Dependencies: MAX8925 MFD helper APIs (`max8925_reg_read`, `max8925_set_bits`), platform IRQs, input core, PM sleep ops interacting with parent `wakeup_flag`.
- Integration role: `probe()` grabs two IRQs from the platform device, allocates/registers an input device, and requests both IRQs with the same threaded handler. The handler reads `MAX8925_ON_OFF_STATUS`, reports `KEY_POWER`, and re-enables hardware hard reset.
- Risks: Suspend/resume manipulate parent `chip->wakeup_flag` using `1 << irq_number`; that assumes IRQ numbers fit that bitmap scheme. No explicit status read is checked for failure in the IRQ handler before reporting.
- Study notes: This is another thin PMIC button leaf. The extra wrinkle is the post-event write rearming hard reset.
