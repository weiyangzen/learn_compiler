# Research: sources/bpf-next/drivers/power/reset/macsmc-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/macsmc-reboot.c`
Purpose: Apple SMC-based reboot/poweroff implementation with NVMEM state tracking.

Important symbols/config: prepare handlers enter SMC atomic mode; final handlers write MBSE actions `off1` or `phra`; reboot notifier sends warning actions `offw`/`rest` and updates optional NVMEM cells like `shutdown_flag` and `boot_stage`. Probe also reads and clears `boot_error_count` / `panic_count`.

Dependencies/integration: Apple SMC MFD API, NVMEM consumer API, reboot notifier, and multiple SYS_OFF modes (`*_PREPARE`, final poweroff/restart).

Risks/study notes: behavior partly depends on optional firmware cells, so field behavior may vary by hardware/firmware; actual completion is not acknowledged beyond delay-and-warn fallback.
