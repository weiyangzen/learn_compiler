# Research: sources/bpf-next/drivers/mfd/88pm860x-core.c

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/mfd/88pm860x-core.c`
- Purpose: main MFD/IRQ core for Marvell 88PM8606/8607 devices; manages nested IRQs, companion-device pairing, and a large set of child blocks (regulators, backlights, LEDs, RTC, touch, charger, codec, etc.).
- Important symbols: large `resource`/`mfd_cell` tables describe register slices and IRQ resources; `pm860x_irqs[]` plus `pm860x_irq_chip` implement custom nested interrupt control; `device_irq_init()` creates a legacy IRQ domain and threaded parent IRQ; `pm8606_osc_enable()` / `pm8606_osc_disable()` export oscillator voting; `pm860x_probe()` optionally parses DT and creates a dummy companion I2C client.
- Dependencies: raw helper functions from `88pm860x-i2c.c`, `irq_domain`, `mfd_add_devices()`, platform data and DT properties, regulator and charger-manager data structures.
- Integration role: this is the family root; it distinguishes PM8606 vs PM8607 by I2C address, may bind both through one probe, and fans out device-specific children based on chip role.
- Risks: `pm860x_irq_sync_unlock()` uses a static `cached[3]` mask array shared across all chip instances; many child-init helpers log and continue on failures, so probe can succeed with partial functionality; `irq_domain_create_legacy()` return value is not stored or checked.
- Study notes: the companion model is central here too, but unlike `88pm80x.c` it creates explicit dummy I2C devices; `pm860x_dt_init()` only reads IRQ clear mode and companion address, so other configuration still depends on platform data.
