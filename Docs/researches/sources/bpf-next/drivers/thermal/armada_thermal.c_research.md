# Research: sources/bpf-next/drivers/thermal/armada_thermal.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/thermal/armada_thermal.c`
- Purpose: multi-generation Marvell Armada thermal driver supporting legacy single-sensor devices and newer syscon-based multi-channel sensors with optional overheat IRQ handling.
- Important symbols: `struct armada_thermal_data` per-SoC descriptors, SoC init functions (`armadaxp_init`, `armada380_init`, etc.), channel switching via `armada_select_channel()`, temperature conversion in `armada_read_sensor()`, overheat interrupt configuration and threaded handler.
- Dependencies/integration: integrates with syscon/regmap, OF thermal zones, optional critical-trip-based IRQ support, and legacy non-syscon DT bindings; one descriptor table drives formulas, register offsets, validity bits, and interrupt registers.
- Risks/study notes: this file has substantial binding-compatibility complexity; on multi-channel hardware only the first thermal zone with a critical trip becomes the hardware overheat interrupt source, so other critical trips are ignored by the IRQ path; channel switching is serialized and validity-polled because the hardware has measurable source-switch latency.
