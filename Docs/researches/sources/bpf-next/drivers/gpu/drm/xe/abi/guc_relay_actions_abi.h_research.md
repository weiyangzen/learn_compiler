# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_relay_actions_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_relay_actions_abi.h`
Defines the VF↔PF relay message payload ABI that rides inside GuC SR-IOV relay actions. Important symbols are version bounds, `GUC_RELAY_ACTION_VF2PF_HANDSHAKE`, `GUC_RELAY_ACTION_VF2PF_QUERY_RUNTIME`, response sizing/count limits, and debug-only selftest opcodes; it depends on `abi/guc_relay_communication_abi.h`. Integration role is the driver-to-driver protocol above GuC transport; risks are version negotiation being mandatory before other messages, variable-length runtime-query responses, and the debug opcode range being explicitly unstable.
