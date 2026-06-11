# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_late_bind_fw_types.h

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_late_bind_fw_types.h`
- Purpose: defines the persistent state for late-bind firmware and its MEI component connection.
- Key symbols: `enum xe_late_bind_fw_id`, `struct xe_late_bind_fw`, `struct xe_late_bind_component`, `struct xe_late_bind`, `XE_LB_MAX_PAYLOAD_SIZE`.
- Dependencies/configuration: uses `gsc_version` from `xe_uc_fw_abi.h`, ordered workqueues, and Intel late-bind component ops.
- Integration role: embedded in `struct xe_device` and indexed by firmware ID.
- Risks/study notes: payload ownership is manual despite drmm allocation; `disable` is the only visible guard for PM-resume reload suppression.
