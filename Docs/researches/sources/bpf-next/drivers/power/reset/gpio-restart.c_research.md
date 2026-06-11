# Research: sources/bpf-next/drivers/power/reset/gpio-restart.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/gpio-restart.c`
Purpose: generic GPIO pulse-based restart driver.

Important symbols/config: OF properties `open-source`, `priority`, `active-delay`, `inactive-delay`, `wait-delay`; handler emits active/inactive/active pulses and waits. Default priority is 129.

Dependencies/integration: gpiod, OF properties, SYS_OFF restart registration.

Risks/study notes: invalid `priority` only logs and falls back instead of failing; unlike the poweroff version, it uses `gpiod_set_value()` rather than the sleeping variant.
