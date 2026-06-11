# Research: sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map.h

Source group: `group-002630-b89e7fa66ad1`
Grouped report: `Docs/researches/groups/group-002630-b89e7fa66ad1_research.md`

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map.h`
- Purpose: MAP protocol API surface plus MAP command definitions.
- Important symbols/config: `struct rmnet_map_control_command` is packed/aligned for on-wire command layout; `enum rmnet_map_commands` defines flow enable/disable commands; function prototypes cover deaggregation, header insertion, command handling, checksum offload, and TX aggregation control.
- Dependencies/integration: uses `<linux/if_rmnet.h>` for on-wire MAP structs/flags and RMNET-specific checksum header types. This header is the contract between handlers, MAP command code, MAP data code, and VND code.
- Risks/study notes: ABI-sensitive bitfields (`cmd_type:2`, `ip_family:2`) and flexible-array command payload mean layout changes would be dangerous. `rmnet_map_add_map_header()` may fail if tailroom is insufficient when padding is requested.
