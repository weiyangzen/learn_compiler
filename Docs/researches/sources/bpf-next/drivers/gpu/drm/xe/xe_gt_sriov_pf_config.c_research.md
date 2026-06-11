# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_config.c

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_config.c`
Purpose: main provisioning engine for per-VF GT resources and scheduler policy, encoded as GuC KLV configuration and mirrored in PF-owned software state. Important symbols/config: KLV push helpers (`pf_push_vf_cfg_*`), provisioning paths for GGTT/LMEM/context IDs/doorbells/scheduler quantum/preempt timeout/priority/thresholds, fair-share heuristics (`pf_profile_*`, `pf_estimate_*`), save/restore (`encode_config()`, `pf_restore_vf_config()`), sanitize/release/push/restart logic, and self-PF config bootstrap. Dependencies/integration: spans GuC CT/buffer/KLV ABI, GGTT allocator, LMEM/BO/LMTT management, migrate clear, GuC ID and doorbell managers, SR-IOV PF master mutex, and GT-type/platform distinctions. Risks/study: this is the densest state machine in the subset; many operations are multi-step and partially reversible, GuC may silently clamp some values, media GT and main GT carry different pieces of VF config, fair-share numbers are heuristic/hardcoded in places, and restore accepts/rejects keys based on firmware version and platform capability.
