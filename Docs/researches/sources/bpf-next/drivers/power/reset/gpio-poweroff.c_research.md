# Research: sources/bpf-next/drivers/power/reset/gpio-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/gpio-poweroff.c`
Purpose: generic GPIO pulse-based poweroff driver.

Important symbols/config: properties `input`, `active-delay-ms`, `inactive-delay-ms`, `timeout-ms`, and `priority`; handler drives active, inactive, active again and waits for shutdown before warning.

Dependencies/integration: gpiod consumer API, firmware properties, and SYS_OFF poweroff registration.

Risks/study notes: all timing uses `mdelay()`, so the handler is fully busy-waiting; `priority > 255` is rejected, but GPIO direction/value calls are otherwise assumed to succeed.
