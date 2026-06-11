# Research: sources/bpf-next/drivers/gpio/gpio-sama5d2-piobu.c

Source group: `group-001313-3b06f0254741`
Grouped report: `Docs/researches/groups/group-001313-3b06f0254741_research.md`

## `sources/bpf-next/drivers/gpio/gpio-sama5d2-piobu.c`
- Purpose: 8-line SAMA5D2 PIOBU GPIO controller living inside the secure module syscon register space.
- Important symbols/config: pin register stride (`PIOBU_BASE + pin * 4`), `PIOBU_DIRECTION`, `PIOBU_SOD`, `PIOBU_PDS`, and `sama5d2_piobu_setup_pin()` which disables tamper detection and tamper-wakeup use for each pin.
- Dependencies/integration: obtains a syscon regmap from the node itself, registers a simple `gpio_chip`, no IRQ support.
- Risks: probe mutates tamper-related system registers for all 8 pins unconditionally; get path first re-reads direction to choose between `PDS` and `SOD`; `can_sleep` is set false even though accesses go through regmap.
- Study notes: output direction and output value are programmed together; this driver is as much about reclaiming secure-module pins for GPIO use as it is about value toggling.
