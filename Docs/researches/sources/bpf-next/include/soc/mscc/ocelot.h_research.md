# Research: sources/bpf-next/include/soc/mscc/ocelot.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot.h`
Extremely broad public header for the Ocelot switch family. It documents PGID semantics, defines many target/register/regfield enums, core structs (`ocelot_ops`, `ocelot_port`, `ocelot`, policer/mirror/MM/PTP support structs), register access macros, and a large API surface covering I/O, packet injection/extraction, initialization, statistics, VLAN/FDB/MDB/bridge/LAG operations, timestamping, policers, mirroring, flower offload, devlink shared buffers, phylink, MAC table operations, PSFP, MRP, and PLL init.

Dependencies span regmap, DSA, PTP, ethtool, switchdev, phylink, and more. Integration role is the main hardware-abstraction and feature-integration header for Ocelot-based switch drivers. Risks are high complexity, feature cross-coupling inside `struct ocelot`, and strong dependence on the register map/enums matching hardware-specific `map` tables. Study note: this file mixes architecture documentation, object model, and operational API; the opening PGID commentary is especially important for understanding forwarding behavior.
