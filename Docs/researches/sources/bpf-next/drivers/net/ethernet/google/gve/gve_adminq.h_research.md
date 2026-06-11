# Research: sources/bpf-next/drivers/net/ethernet/google/gve/gve_adminq.h

Source group: `group-002459-505e13fe63e6`
Grouped report: `Docs/researches/groups/group-002459-505e13fe63e6_research.md`

## `sources/bpf-next/drivers/net/ethernet/google/gve/gve_adminq.h`
Purpose: protocol/ABI header for `gve` admin queue commands, device descriptors, device options, flow rules, RSS configuration, stats/reporting payloads, and command prototypes.

Important symbols/configuration:
- Opcode enums:
  - `enum gve_adminq_opcodes`
  - `enum gve_adminq_extended_cmd_opcodes`
- Status codes:
  - `enum gve_adminq_statuses`
- Device descriptor / option structs:
  - `gve_device_descriptor`
  - `gve_device_option*` variants for GQI/DQO, jumbo frames, buffer sizes, ring modification, flow steering, RSS, NIC timestamp
- Device option ids and feature masks:
  - `enum gve_dev_opt_id`
  - `enum gve_dev_opt_req_feat_mask`
  - `enum gve_sup_feature_mask`
- Driver capability advertisement:
  - `enum gve_driver_capbility`
  - `GVE_DRIVER_CAPABILITY_FLAGS*`
  - `struct gve_driver_info`
- Command payload structs:
  - configure/deconfigure resources
  - register/unregister page list
  - create/destroy TX/RX queue
  - set driver parameter
  - report stats / link speed / NIC timestamp
  - get ptype map
  - verify driver compatibility
  - configure/query flow rules
  - configure/query RSS
- Shared data structs:
  - `gve_queue_resources`
  - `gve_stats_report`, `stats`
  - `gve_ptype_map`
  - `gve_nic_ts_report`
- `union gve_adminq_command` fixed at 64 bytes with static asserts throughout.

Dependencies:
- Linux build assertions and ETH constants.
- `struct gve_flow_spec` comes from `gve.h`.

Integration role:
- This is the hardware/firmware-facing ABI contract used by `gve_adminq.c`.
- Static asserts make layout part of compile-time correctness.

Risks:
- Endianness is explicit everywhere; callers must correctly convert all fields.
- `struct gve_device_option_modify_ring` member is named `supported_featured_mask`, which differs from the pattern elsewhere; code must use the exact field name.
- The normal command format caps payload size, pushing larger commands through the extended-command indirection mechanism.

Study notes:
- This header is the authoritative reference for command structure sizes and wire fields.
- When reviewing `gve_adminq.c`, cross-check every command fill against these struct definitions and static size constraints.
