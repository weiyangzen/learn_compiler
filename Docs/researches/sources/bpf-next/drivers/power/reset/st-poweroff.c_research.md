# Research: sources/bpf-next/drivers/power/reset/st-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/st-poweroff.c`
Purpose: STMicroelectronics restart driver via syscfg registers.

Important symbols/config: static `reset_syscfg` table currently only covers STiH407 offsets/masks; handler clears reset and unmask bits through a global `st_restart_syscfg`; restart notifier priority is 192.

Dependencies/integration: syscon phandle `"st,syscfg"` and restart notifier chain.

Risks/study notes: global mutable pointer means only one active instance is expected; despite filename/comment wording, the implementation is restart-only.
