# Research: sources/bpf-next/drivers/power/reset/xgene-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/xgene-reboot.c`
Purpose: APM X-Gene restart driver.

Important symbols/config: probe maps a CSR block and optional DT `mask` defaulting to all ones; handler writes that mask to the CSR, waits 1s, then logs failure if still alive.

Dependencies/integration: platform MMIO and restart sys_off registration.

Risks/study notes: restart only; the comment explicitly says shutdown is board-specific and should use another driver such as GPIO poweroff.
