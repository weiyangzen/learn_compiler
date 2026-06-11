# Research: sources/bpf-next/include/uapi/cxl/features.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/cxl/features.h`
Purpose: UAPI for CXL mailbox “feature” commands, especially Get Supported Features / Get Feature / Set Feature payloads.

- Important symbols/config: `__uapi_uuid_t` with kernel-side aliasing to `uuid_t`; packed structs `cxl_mbox_get_sup_feats_in`, `cxl_feat_entry`, `cxl_mbox_get_sup_feats_out`, `cxl_mbox_get_feat_in`, `cxl_mbox_set_feat_in`; effect bits `CXL_CMD_*`; feature flags `CXL_FEATURE_F_*`; enums `cxl_get_feat_selection`, `cxl_set_feat_flag_data_transfer`; transfer mask macros.
- Dependencies: `linux/types.h`; kernel-only `linux/uuid.h`; macros like `BIT`, `GENMASK`, `__struct_group`, `__counted_by_le`.
- Integration role: defines binary mailbox payloads for userspace tooling speaking to CXL device feature-management commands.
- Risks: packed layout and UUID alignment comments matter; flexible arrays are length-driven by little-endian count fields. Requires careful reserved-field zeroing. Kernel-only type substitution means mixed kernel/userspace compilation must respect alignment note.
- Study notes: command-effect bitfields and version fields are central for negotiating mutable vs persistent feature behavior.
