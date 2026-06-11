# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_xgmi_if.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ta_xgmi_if.h`
- Purpose: TA ABI for XGMI topology/session management.
- Important symbols/configuration: `enum ta_command_xgmi`, `enum ta_xgmi_status`, `enum ta_xgmi_assigned_sdma_engine`, node/link structs, extended peer-link structs with port-number arrays, and `struct ta_xgmi_shared_memory`.
- Dependencies: standalone protocol header; interoperates with XGMI management logic elsewhere.
- Integration role: defines how the driver asks the TA to initialize topology, query node/hive IDs, fetch/set topology tables, and retrieve peer-link counts or detailed port mappings.
- Risks: topology arrays are fixed-size (`64` nodes, `8` ports), so host code must manage truncation/continuation via `flag_extend_link_record`. Capability negotiation for port-number support is packed into `caps_flag`.
- Study notes: the existence of both `GET_PEER_LINKS` and `GET_EXTEND_PEER_LINKS` shows protocol evolution without breaking older TA implementations.
