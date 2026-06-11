# Research: sources/bpf-next/drivers/power/reset/at91-sama5d2_shdwc.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/at91-sama5d2_shdwc.c`
Purpose: newer AT91-compatible shutdown-controller driver with richer wake-input and debouncer configuration.

Important symbols/config: `struct reg_config` abstracts bit positions across `sama5d2`, `sam9x60`, and `sama7g5`; DT properties `debounce-delay-us`, `atmel,wakeup-rtc-timer`, `atmel,wakeup-rtt-timer`, and per-child `reg` / `atmel,wakeup-active-high` shape `AT91_SHDW_MR` and `AT91_SHDW_WUIR`; `at91_poweroff()` also switches master clock to slow clock before shutdown.

Dependencies/integration: uses PMIC/PMC/DDRC headers, OF child traversal, global `pm_power_off`, and probe-time lookup of PMC/DDRAMC nodes by compatible.

Risks/study notes: singleton `at91_shdwc` is enforced with `-EBUSY`; manual `iounmap()` and global pointers mean lifecycle is more delicate than devm-only drivers; wake-source reporting is limited to the configured bit layout.
