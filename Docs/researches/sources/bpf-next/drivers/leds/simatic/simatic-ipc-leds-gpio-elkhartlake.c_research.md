# Research: sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-elkhartlake.c

Source group: `group-002068-3fe36ad6bad3`
Grouped report: `Docs/researches/groups/group-002068-3fe36ad6bad3_research.md`

## `sources/bpf-next/drivers/leds/simatic/simatic-ipc-leds-gpio-elkhartlake.c`
- Purpose: Elkhart Lake-specific wrapper around the shared GPIO LED core.
- Important symbols/config: one `gpiod_lookup_table` for six LEDs on GPIO controller `INTC1020:04`; no extra control-line table.
- Dependencies/integration: probe/remove just forward to the common core with `table_extra == NULL`.
- Risks/study notes: correctness depends entirely on the hard-coded GPIO mapping; because remove passes `NULL` for the extra table, the core remove helper’s null-handling is a critical detail.
