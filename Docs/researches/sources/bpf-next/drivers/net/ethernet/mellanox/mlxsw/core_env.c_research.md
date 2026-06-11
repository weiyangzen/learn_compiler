# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_env.c

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_env.c`
- Purpose: environment/module management for optics and line cards. It handles EEPROM reads/writes, module info discovery, temperature thresholds, overheat events, power mode policy, reset, and per-module cached state.
- Important symbols: `struct mlxsw_env` owns per-slot arrays of `struct mlxsw_env_line_card`; each module has `struct mlxsw_env_module_info` with overheat counters, module type, port usage counts, and power policy; `mlxsw_env_init()` wires event listeners and linecard callbacks.
- Event flow: MTWE events update module overheat state/counters asynchronously on the ordered workqueue; PMPE plug events re-enable temperature monitoring after module insertion; linecard active/inactive callbacks re-query module counts/types and reapply cached power policies.
- EEPROM/power handling: reads and writes go through `MCIA`; module power mode changes sequence disable -> PMMP low-power override -> re-enable; policy `AUTO` switches to high power when the first mapped port goes administratively up and back to low power when the last one goes down.
- Dependencies visible here: ethtool module APIs, SFP/QSFP/CMIS identifier parsing, many mlxsw registers (`MCIA`, `MTMP`, `MTWE`, `PMPE`, `PMMP`, `PMAOS`, `MGPIR`, `PMTM`, `MCION`, `MCAM`), and linecard event registration from the core.
- Integration role: this is the transceiver-facing service layer used by port/ethtool code and tied into the linecard subsystem so modular systems behave like one consistent module-management domain.
- Risks: state is split between live hardware and cached per-module policy, so inactive line cards defer hardware application; locking is essential because event work mutates module state; `mlxsw_env_module_event_disable()` is empty in this subset, so enable/disable symmetry is not implemented here.
- Study notes: follow `mlxsw_env_init()` first, then the power-mode path (`mlxsw_env_module_port_up/down()` plus `mlxsw_env_set_module_power_mode_apply()`), then the MTWE/PMPE work handlers.
