# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson_hwmon.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/loongson_hwmon.h`
Purpose: hardware-monitor and fan-policy ABI for Loongson64. It defines temperature bounds, `get_temp_fun`, `enum fan_control_mode`, `struct temp_range`, and `struct loongson_fan_policy`, integrating thermal sensors with fan control policy logic. Risks/study: `struct loongson_fan_policy` includes a `delayed_work`, so policy objects are active state, not just configuration.
