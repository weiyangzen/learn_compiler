# Research: sources/bpf-next/include/target/target_core_base.h

Source group: `group-003854-5764cbd91d44`
Grouped report: `Docs/researches/groups/group-003854-5764cbd91d44_research.md`

## `sources/bpf-next/include/target/target_core_base.h`
- Purpose: foundational target-core object model and constants. It defines generic SCSI target command/session/device/HBA/LUN/ACL state, sense taxonomies, protection enums, persistent reservation state, ALUA state, and many inline helpers.
- Important symbols/configuration: large set of protocol constants (`TRANSPORT_SENSE_BUFFER`, inquiry/VPD sizes, device attribute defaults `DA_*`). Core enums include `transport_state_table`, `se_cmd_flags_table`, `tcm_sense_reason_table`, task management request/response enums, and protection operation/type enums.
- Key data structures: `se_cmd` is the generic command object with execution/completion callbacks, SG/protection mappings, command state, sense state, and per-command work/kref fields. `se_session`, `se_node_acl`, `se_portal_group`, `se_lun`, `se_device`, and `se_hba` form the target-core hierarchy. T10 structures (`t10_alua*`, `t10_vpd`, `t10_wwn`, `t10_pr_registration`, `t10_reservation`) encode standards-level metadata and reservation state.
- Dependencies/integration: depends on configfs, DMA direction, refcounting, semaphores, completions, per-cpu refs, and sbitmap tags. It is the substrate consumed by iSCSI core headers and by backend/fabric ops headers in this work item.
- Risks/study notes: this header encodes a lot of implicit invariants. `se_cmd` alone mixes frontend fabric state, backend execution state, reservation/protection state, and memory mapping state, so lifecycle bugs are plausible. Inline helpers like `target_free_tag()` and atomic barrier wrappers show that ordering is important, not just raw refcounts.
