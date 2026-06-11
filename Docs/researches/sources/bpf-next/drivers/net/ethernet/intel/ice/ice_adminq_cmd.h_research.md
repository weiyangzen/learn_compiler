# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_adminq_cmd.h

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_adminq_cmd.h`
- Purpose: shared firmware/software contract header for ICE Admin Queue commands, descriptors, event payloads, and associated enums/bitfields.
- Important symbols/configuration: defines the AQ structs and masks used throughout this subset, especially devlink-relevant pieces such as `enum ice_local_fwd_mode`, `struct ice_aqc_get_port_options*`, NVM structs (`ice_aqc_nvm`, `ice_aqc_nvm_tx_topo_user_sel`), scheduler topology structs, health-status enums/structs, and the master `enum ice_adminq_opc`.
- Dependencies: imports `libie` adminq base definitions and standard kernel integer/network types; many driver modules depend on these layout definitions matching firmware exactly.
- Integration role: this is effectively the low-level ABI for control-plane communication with device firmware. `devlink.c`, `health.c`, and `port.c` all decode or populate these layouts directly.
- Risks: all structs are ABI-sensitive; packing/alignment/bitmask mistakes would break firmware communication. Many fields are multi-use between command, response, and event contexts, so callers must apply the right interpretation.
- Study notes: for this work item, the highest-value parts are the health-status enums, port option/NVM structs, scheduler element structs, and opcodes like `ice_aqc_opc_get_port_options`, `ice_aqc_opc_nvm_update_empr`, and `ice_aqc_opc_get_health_status`.
