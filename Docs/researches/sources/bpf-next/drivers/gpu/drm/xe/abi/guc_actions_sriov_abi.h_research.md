# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_sriov_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_sriov_abi.h`
Defines the SR-IOV-specific GuC action ABI: PF/VF relay transport, VF state/adverse-event notifications, version matching, VGT/VF config updates, VF control, reset, migration save/restore, and resource-fixup signaling. Important symbols are the `XE_GUC_ACTION_*`/`GUC_ACTION_*` opcodes plus per-message length/field masks such as `VF2GUC_MATCH_VERSION_*`, `PF2GUC_UPDATE_VF_CFG_*`, and relay bounds derived from `GUC_RELAY_MSG_MAX_LEN`; it depends on `guc_communication_ctb_abi.h` for HXG/CTB field definitions and is the main contract between host drivers and GuC for SR-IOV lifecycle/configuration. Risks/study notes: several request macros use `EVENT_MSG_*` aliases despite comments saying request/CTB request, so treat names carefully; `GUC_PF_NOTIFY_VF_ENABLE` and `GUC_PF_NOTIFY_VF_FLR` both equal `1u`, implying event meaning is disambiguated by `VFID`; `RESFIX_START/DONE` semantics changed at compatibility `1.27.0`, so version-sensitive callers matter.
