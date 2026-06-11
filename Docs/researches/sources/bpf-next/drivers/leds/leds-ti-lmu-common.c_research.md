# Research: sources/bpf-next/drivers/leds/leds-ti-lmu-common.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-ti-lmu-common.c`
Purpose: shared helper library for TI LMU LED drivers, abstracting brightness register writes, runtime ramp encoding, and property parsing.

Important symbols/configuration: `ti_lmu_common_set_brightness()` handles both 8-bit and 11-bit brightness layouts; `ramp_table[]` plus `ti_lmu_common_convert_ramp_to_index()` map microsecond ramp requests to one of 16 hardware indices; `ti_lmu_common_get_ramp_params()` and `ti_lmu_common_get_brt_res()` parse `ramp-up-us`, `ramp-down-us`, and `ti,brightness-resolution`.

Dependencies/integration: exported symbols consumed by other LMU LED drivers, `regmap`, and `struct ti_lmu_bank` from the shared header.

Risks/study notes: ramp mapping is nearest-value rather than exact, so behavior is approximate by design. Missing ramp properties only emit warnings and default to zero.
