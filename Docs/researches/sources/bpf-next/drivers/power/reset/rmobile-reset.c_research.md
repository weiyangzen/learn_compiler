# Research: sources/bpf-next/drivers/power/reset/rmobile-reset.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/rmobile-reset.c`
Purpose: Renesas R-Mobile restart driver.

Important symbols/config: handler writes `RESCNT2_PRES` to reset-control register bank 2; probe maps platform resource index 1 and registers a high-priority restart sys_off handler.

Dependencies/integration: platform MMIO and OF compatible `renesas,sysc-rmobile`.

Risks/study notes: comment assumes some external HPB semaphore state is already correct; the driver itself does not acquire it.
