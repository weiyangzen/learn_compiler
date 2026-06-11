# Research: sources/bpf-next/drivers/power/reset/at91-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/at91-poweroff.c`
Purpose: legacy AT91 shutdown-controller poweroff driver using global `pm_power_off`.

Important symbols/config: static `at91_shdwc` stores mapped shutdown and optional DDR controller bases plus slow clock; `at91_poweroff()` is ARM assembly that optionally powers down LPDDR2/3 then writes `AT91_SHDW_KEY | AT91_SHDW_SHDW`; DT properties configure wakeup mode/counter/RTC/RTT bits in `AT91_SHDW_MR`.

Dependencies/integration: uses platform MMIO mapping, slow clock enable, compatible-node lookup for `atmel,sama5d3-ddramc`, and old global `pm_power_off`.

Risks/study notes: global state means only one instance can own shutdown; DDR handling only keeps the mapping if controller type is LPDDR2/3; failure paths correctly disable the clock, but the shutdown path itself is architecture-specific inline assembly.
