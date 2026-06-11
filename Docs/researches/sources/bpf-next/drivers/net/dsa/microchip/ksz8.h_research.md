# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz8.h

Source group: `group-002366-c80d3bd41f47`
Grouped report: `Docs/researches/groups/group-002366-c80d3bd41f47_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz8.h`
- Purpose: internal interface header for the KSZ8 family implementation.
- Important symbols:
  - Declares setup/reset/init/exit hooks, PHY accessors, VLAN/FDB/MDB operations, MIB readers, mirror helpers, CPU-port config, PME helpers, phylink MAC link-up hook, and family-specific port-address helpers.
- Dependencies/integration:
  - Used by `ksz8863_smi.c` and presumably shared KSZ common code.
  - Exposes two addressing styles: generic KSZ8 and KSZ8463-specific.
- Risks:
  - This header is broad; most family functionality is exposed as free functions rather than a narrower ops table.
- Study notes:
  - Good index into `ksz8.c` responsibilities.
