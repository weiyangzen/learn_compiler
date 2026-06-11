# Research: sources/bpf-next/drivers/phy/microchip/sparx5_serdes.h

Source group: `group-002978-c11dc3c4005e`
Grouped report: `Docs/researches/groups/group-002978-c11dc3c4005e_research.md`

## `sources/bpf-next/drivers/phy/microchip/sparx5_serdes.h`
Purpose: shared types and inline MMIO helpers for the Sparx5/LAN969x SerDes driver.

Important symbols/configuration:
- Core enums define SerDes type (`SPX5_SDT_*`), logical mode (`SPX5_SD_MODE_*`), CMU source (`SPX5_SD10G28_CMU_*`), and matched target family.
- `struct sparx5_serdes_macro` is the per-PHY runtime object storing logical index, translated hardware index, current mode, speed, media, and backpointer to private state.
- `struct sparx5_serdes_match_data` packages family-specific constants, IO maps, and small callback ops.
- Inline helpers `sdx5_addr`, `sdx5_rmw`, `sdx5_inst_rmw`, `sdx5_rmw_addr`, and `sdx5_inst_get` are the abstraction layer used throughout the implementation.

Dependencies:
- Includes `sparx5_serdes_regs.h`; relies on composite register macros with embedded target/instance metadata.

Integration role:
- This header is the internal driver framework that lets one implementation support different register banks and lane topologies with the same code paths.

Risks:
- The helper API assumes callers pass the encoded register macro pieces in the correct order; mistakes would compile cleanly but hit wrong addresses.
- `WARN_ON` guards exist for instance bounds in some helpers, but incorrect addressing is still mostly a runtime concern.

Study notes:
- This file explains the architectural style of `sparx5_serdes.c`: register macros are not plain constants, and the helper layer is what turns them into addresses and read-modify-write operations.
