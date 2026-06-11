# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_types.h

Source group: `group-001835-6f3fc121af5a`
Grouped report: `Docs/researches/groups/group-001835-6f3fc121af5a_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gt_sriov_pf_types.h`
- Purpose: aggregates all PF-side GT virtualization state and per-VF metadata.
- Important symbols: `struct xe_gt_sriov_metadata` bundles `config`, `monitor`, `control`, negotiated `version`, and `migration`; `struct xe_gt_sriov_pf` owns workers, service, control, policy, spare config, and `vfs`.
- Dependencies/integration: central layout consumed across PF modules; `control_state_index()` in control code relies on array layout to recover VFID from a control-state pointer.
- Risks: array-order assumptions make layout changes nontrivial; per-VF metadata mixes long-lived config with transient state.
- Study notes: this is the top-level schema for PF SR-IOV state on each GT.
