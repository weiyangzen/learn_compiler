# Research: sources/bpf-next/drivers/power/reset/axxia-reset.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/axxia-reset.c`
Purpose: restart handler for LSI Axxia SoCs.

Important symbols/config: handler writes access key, selects internal boot source, marks efuse read done, and asserts chip reset through syscon offsets `SC_*`. Probe registers a restart sys_off handler with priority 128.

Dependencies/integration: DT supplies a `"syscon"` phandle; implementation is pure regmap writes.

Risks/study notes: no readback or delay verifies reset took effect; it is restart-only.
