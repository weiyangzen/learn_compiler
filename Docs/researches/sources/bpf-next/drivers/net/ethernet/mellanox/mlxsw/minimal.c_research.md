# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/minimal.c

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/minimal.c`
- Purpose: a stripped-down mlxsw driver that exposes transceiver modules as Ethernet netdevs and ethtool EEPROM/power/reset controls, primarily over I2C.
- Important symbols: `struct mlxsw_m` holds core/bus pointers, base MAC, slot/module topology, and per-slot module-to-port mappings; `struct mlxsw_m_port` carries local port and module identity; `mlxsw_m_ports_module_map()` derives slot/module ownership from `PMLP`; `mlxsw_m_port_create()` creates netdevs and links them to mlxsw core ports.
- Configuration: firmware compatibility floor is fixed by `mlxsw_m_fw_rev` (`minor 2000`, `subminor 1886`). Slot/module topology is inferred from `MGPIR`; linecards are tracked with flexible `module_to_port[]` arrays.
- Dependencies: netdev/ethtool APIs, mlxsw core, environment helpers (`mlxsw_env_*`), and the common I2C transport registration wrapper.
- Integration role: acts as a small top-level mlxsw driver implementation (`struct mlxsw_driver`) plus an I2C module driver. It registers for linecard active/inactive callbacks so ports appear and disappear with slot state.
- Risks: module mapping logic assumes one representative local port per module cluster and skips repeated modules via `last_module`; wrong `PMLP` semantics would lead to missing or duplicated ports. Slot activity bookkeeping is separate from core linecard state and must stay synchronized through callbacks.
- Study notes: module numbering passed to user-facing ethtool helpers is slot-aware, and MAC addresses are generated from `PPAD` plus module/slot-derived offsets rather than being individually queried.
