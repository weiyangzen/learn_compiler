# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/phy.h

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/phy.h`
- Purpose: public header for PHY/PPU access helpers.
- Important symbols: page register constants, chip-specific PHY access prototypes, generic read/write/page APIs, and lifecycle hooks `mv88e6xxx_phy_init/destroy/setup`.
- Integration: consumed by the rest of the driver wherever direct PHY or paged register access is needed.
- Risks and study notes: the interface is deliberately thin; capability checks happen in `phy.c`, so callers should expect `-EOPNOTSUPP` for unsupported buses or operations.
