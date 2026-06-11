# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global2.c`
- Purpose: provides Global2 register access plus substantial functionality: reserved multicast-to-CPU control, trunk/device mapping, ingress rate limiting commands, PVT access, switch MAC programming, ATU stats, EEPROM I/O, internal/external SMI PHY access, watchdog handling, and a nested IRQ domain.
- Important symbols: `mv88e6xxx_g2_pvt_read/write()`, `mv88e6xxx_g2_{get,set}_eeprom{8,16}()`, and `mv88e6xxx_g2_smi_phy_{read,write}_{c22,c45}()` are major reusable helpers; `mv88e6xxx_g2_irq_setup()` builds a 16-line irqdomain hanging off Global1’s device interrupt; watchdog ops are delegated through `chip->info->ops->watchdog_ops`.
- Integration: this file is the backbone for EEPROM/MDIO/PTP-adjacent access, devlink ATU occupancy accounting, PCS/PHY support, and interrupt plumbing.
- Risks and study notes: many interfaces require strict busy-bit sequencing; the 16-bit EEPROM helpers do partial-word read-modify-write for odd offsets and enforce `WRITE_EN`, while watchdog recovery for 6390 can trigger a chip reset from IRQ context via the chip ops.
