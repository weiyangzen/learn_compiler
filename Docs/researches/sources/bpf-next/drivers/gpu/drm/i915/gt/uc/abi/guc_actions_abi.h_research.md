# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_abi.h

Source group: `group-001682-9202fd2bc598`
Grouped report: `Docs/researches/groups/group-001682-9202fd2bc598_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/abi/guc_actions_abi.h`
- Purpose/integration: ABI constants for GuC host actions, especially HXG/MMIO requests like `HOST2GUC_SELF_CFG` and `HOST2GUC_CONTROL_CTB`, plus older action/status enums still consumed by driver code.
- Key symbols/deps/risks: Important macros define message lengths and bitfields for KLV self-config and CTB enable/disable, while enums cover legacy action IDs, RC/preempt options, report status, sleep-state status, and TLB invalidation modes. This file is pure protocol contract: any mismatch with firmware semantics is a compatibility break.
