# Research: sources/bpf-next/drivers/power/reset/brcm-kona-reset.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/brcm-kona-reset.c`
Purpose: Broadcom Kona soft-reset driver.

Important symbols/config: two registers at offsets 0 and 4; reset requires first unlocking write access with `RSTMGR_WR_PASSWORD` then writing `0` to the soft-reset register. Probe maps the MMIO block and registers restart only.

Dependencies/integration: platform/OF driver, sys_off handler, direct MMIO.

Risks/study notes: uses a global mapped base, so it assumes a single instance; no error handling once the handler runs.
