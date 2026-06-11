# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_config.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_config.h`
Purpose: declaration header for the PF provisioning/configuration subsystem. Important symbols: getters/setters for GGTT, LMEM, contexts, doorbells, scheduler quantum/timeouts, thresholds, save/restore, sanitize/release/push, fair provisioning, and debug-print helpers. Dependencies/integration: broad API surface consumed by SR-IOV control/policy/debug code. Risks/study: locking expectations vary by function (`*_locked` vs unlocked variants), so call-site discipline matters.
