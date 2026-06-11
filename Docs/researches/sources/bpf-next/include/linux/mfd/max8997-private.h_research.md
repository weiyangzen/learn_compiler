# Research: sources/bpf-next/include/linux/mfd/max8997-private.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/max8997-private.h`
- Purpose: private/internal register and IRQ definitions for MAX8997/MAX8966 PMIC, MUIC, RTC, haptic, GPIO, charger, and interrupt controller state.
- Important symbols: dense PMIC register enum, MUIC status/control masks, haptic/RTC register enums, grouped IRQ source model (`max8997_irq_source`), logical IRQ enum (`max8997_irq`), and `struct max8997_dev`.
- Dependencies/integration: uses `linux/i2c.h`, `linux/export.h`, and `linux/irqdomain.h`; exposes internal register access helpers and IRQ init/resume entry points for MFD subdrivers.
- Risks: `reg_dump` size is computed by summing end markers from different register spaces, which is compact but non-obvious; multiple slave devices behind one chip raise addressing/context mistakes.
- Study notes: the header reveals the driver architecture well: one parent object owns multiple I2C children plus irq-domain-backed demuxing and cached mask arrays per IRQ group.
