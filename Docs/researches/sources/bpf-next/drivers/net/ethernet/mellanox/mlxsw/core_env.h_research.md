# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_env.h

Source group: `group-002577-d4f7360f42f9`
Grouped report: `Docs/researches/groups/group-002577-d4f7360f42f9_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_env.h`
- Purpose: public environment-management API for module EEPROM, temperature, reset, power-mode, overheat counters, and port-to-module lifecycle hooks.
- Important symbols: getters/setters for EEPROM-by-page and power mode, `mlxsw_env_reset_module()`, `mlxsw_env_module_port_map()` / `_unmap()` / `_port_up()` / `_port_down()`, and `mlxsw_env_init()` / `fini()`.
- Integration role: other mlxsw layers can stay agnostic of the register details in `core_env.c` and call this header for optic/module operations and policy notifications.
- Risks: callers must provide correct slot/module indices and, for some APIs, valid `extack` storage; the port map/up/down hooks are part of the power-policy correctness path, so missing calls would desynchronize cached module state from port state.
- Study notes: read this together with `core.h`’s `mlxsw_core_env()` accessor to see how environment services are attached to the broader core object.
