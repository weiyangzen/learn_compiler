# Research: sources/bpf-next/include/linux/mfd/max8998-private.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/max8998-private.h`
- Purpose: private MAX8998/LP3974/LP3979 register map, IRQ numbers, variant IDs, and master-device state for the MFD core.
- Important symbols: register enum for IRQ/status/charger/regulator blocks, IRQ enum and per-bit mask macros, variant enum, `MAX8998_ENRAMP`, and `struct max8998_dev`.
- Dependencies/integration: expects I2C-backed PMIC/RTC children and irq-domain support; exports IRQ init/exit/resume plus register read/write/update helpers for internal consumers.
- Risks: register enum uses implicit consecutive numbering rather than literal hardware offsets, so it only works if backing code maps enum positions directly to real device register indices.
- Study notes: compared with MAX8997, this is a smaller, simpler parent model: one main I2C client, one RTC client, four IRQ registers, cached masks, and variant-specific behavior through `type`.
