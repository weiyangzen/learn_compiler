# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/global1.c`
- Purpose: provides generic Global1 register accessors and common control flows for reset, PPU state, EEPROM completion, MAC programming, priority maps, monitor/cpu port routing, RMU disable, and statistics.
- Important symbols: `mv88e6xxx_g1_read/write/wait_*()` are the base primitives; reset/PPU helpers are chipset-specific (`mv88e6185_*`, `mv88e6250_*`, `mv88e6352_*`); `mv88e6xxx_g1_stats_snapshot/read/clear()` drive the stats state machine through `MV88E6XXX_G1_STATS_OP`.
- Integration: almost every higher-level block in this subset depends on these helpers, especially devlink snapshots, ATU/VTU logic, PHY/PPU coordination, and monitoring features.
- Risks and study notes: many operations assume exact hardware bit semantics and completion polling; `mv88e6xxx_g1_is_eeprom_done()` relies on a read-clear interrupt bit and treats `0xffff` specially, so sequencing around resets matters.
