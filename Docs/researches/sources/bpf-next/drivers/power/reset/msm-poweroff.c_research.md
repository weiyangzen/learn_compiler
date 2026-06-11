# Research: sources/bpf-next/drivers/power/reset/msm-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/msm-poweroff.c`
Purpose: Qualcomm PS_HOLD drop driver reused for both restart and poweroff.

Important symbols/config: one mapped register `msm_ps_hold`; handler writes `0` then delays 10 seconds. Probe registers both restart and poweroff sys_off handlers.

Dependencies/integration: platform MMIO resource and sys_off framework.

Risks/study notes: probe ignores both `devm_register_sys_off_handler()` return values; restart and poweroff share the exact same mechanism, so platform firmware must distinguish outcomes.
