# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_relay_communication_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_relay_communication_abi.h`
Defines the relay transport model and max relay message size, tying VF/PF messaging to the underlying GuC SR-IOV actions and CTB limits. Key symbols are `GUC_RELAY_MSG_MIN_LEN/MAX_LEN`, the static assertion comparing PF/VF relay wrapper sizes, and relay error codes aligned loosely with errno values; it depends on `guc_actions_sriov_abi.h`, `guc_communication_ctb_abi.h`, and `guc_messages_abi.h`. Its integration role is as the transport contract and size/error boundary for `guc_relay_actions_abi.h`; main study note is that message size is constrained indirectly by embedded CTB action overhead, not just raw CTB capacity.
