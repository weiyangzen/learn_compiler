# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_abi.h

Source group: `group-001829-f6df0f6732c6`
Grouped report: `Docs/researches/groups/group-001829-f6df0f6732c6_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_abi.h`
- Purpose: GuC action ID and message-format ABI catalog, covering both documented modern HXG actions and a large legacy action enum used across xe GuC integration.
- Important symbols: `GUC_ACTION_HOST2GUC_SELF_CFG`, `GUC_ACTION_HOST2GUC_CONTROL_CTB`, related request/response field macros, `enum xe_guc_action`, TLB invalidation enums/macros, report/preempt/sleep-state enums, and G2G registration masks.
- Dependencies/integration: macro-heavy ABI header expected to pair with GuC HXG definitions from other headers; it is a central constant source for xe GuC submission/control code.
- Risks/study notes: mixed “documented” and “legacy definitions” make it easy to blur protocol generations; many macros depend on other HXG macros not shown here, so study this alongside the GuC transport headers.
