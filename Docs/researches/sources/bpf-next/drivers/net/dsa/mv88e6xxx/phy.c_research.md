# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/phy.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/phy.c`
- Purpose: provides generic PHY register access, page switching helpers, and PPU disable/reenable coordination for chips where direct PHY access must temporarily stop the polling unit.
- Important symbols: `mv88e6xxx_phy_{read,write,_c45}` dispatch through chip ops and the default MDIO bus; `mv88e6xxx_phy_page_{read,write}` manage register 22 paging; `mv88e6xxx_phy_ppu_access_get/put()` serialize temporary PPU disable with a timer/workqueue-based delayed re-enable.
- Integration: chip-specific PHY ops are selected from `chip->info->ops`; setup/init/destroy wire the PPU state machine into driver lifecycle.
- Risks and study notes: PHY page writes restore page 0 afterward, so callers must not assume page persistence; the delayed PPU re-enable logic is intentionally “ugly” and race-aware, using `mutex_trylock()` in workqueue context.
