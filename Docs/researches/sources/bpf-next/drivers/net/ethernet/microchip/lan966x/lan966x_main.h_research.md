# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_main.h

Source group: `group-002590-92e8128f9fcf`
Grouped report: `Docs/researches/groups/group-002590-92e8128f9fcf_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_main.h`
- Purpose and symbols: primary internal ABI for LAN966x. It defines hardware constants, port/queue/PGID geometry, IFH/PTP/FDMA constants, all core structs (`lan966x`, `lan966x_port`, RX/TX state, PTP PHCs, QoS state), subsystem prototypes, and register access wrappers `lan_rd/lan_wr/lan_rmw`.
- Integration, risks, study notes: nearly every compilation unit depends on this header. It is the fastest way to understand object ownership and cross-subsystem touch points. The inline register helpers only `WARN_ON` bad indices, so misuse is caught weakly at runtime rather than type-safe at compile time.
