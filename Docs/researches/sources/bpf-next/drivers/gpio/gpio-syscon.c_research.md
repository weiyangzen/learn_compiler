# Research: sources/bpf-next/drivers/gpio/gpio-syscon.c

Source group: `group-001314-43bc9a23caec`
Grouped report: `Docs/researches/groups/group-001314-43bc9a23caec_research.md`

## `sources/bpf-next/drivers/gpio/gpio-syscon.c`
- Purpose: generic syscon/regmap-backed GPIO driver for small GPIO blocks embedded in system controller registers.
- Important symbols/config: `struct syscon_gpio_data` describes per-compatible bit layout and capabilities; compatible-specific configs include CLPS711X, Keystone DSP, and RK3328 mute GPIO.
- Dependencies/integration: relies on `regmap`, `syscon_regmap_lookup_by_phandle()` / parent syscon fallback, and `gpio,syscon-dev` phandle cells for data/direction register bit offsets.
- Risks/study notes: `direction_input()` / `direction_output()` do not propagate `regmap_update_bits()` failures for direction changes; probe logs missing offsets but may continue with zeroed offsets if properties are absent.
