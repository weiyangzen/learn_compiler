# Research: sources/bpf-next/drivers/reset/reset-hsdk.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-hsdk.c`
Purpose: Synopsys HSDK platform reset driver using separate control and trigger registers.

Important symbols/configuration: `rst_map[]` converts logical IDs to control bits; `hsdk_reset_config()` selects the target block, and `hsdk_reset_do()` starts a software reset then polls for auto-clear. `.deassert` is aliased to `.reset`, not a level release.

Dependencies/integration: Two MMIO resources are required: one control selector and one reset trigger block; registered via plain `reset_controller_register()`.

Risks/study notes: API semantics are unusual: deasserting a reset actually triggers a reset pulse. Consumers expecting persistent deassert support would misinterpret it, but that appears to match hardware capabilities.
