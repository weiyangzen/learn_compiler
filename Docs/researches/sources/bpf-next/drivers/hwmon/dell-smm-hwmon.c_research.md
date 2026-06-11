# Research: sources/bpf-next/drivers/hwmon/dell-smm-hwmon.c

Source group: `group-001882-1c55d8243499`
Grouped report: `Docs/researches/groups/group-001882-1c55d8243499_research.md`

## `sources/bpf-next/drivers/hwmon/dell-smm-hwmon.c`
- Purpose: Dell SMM BIOS hwmon driver supporting temperatures, fans, PWM/fan control, thermal cooling devices, and optionally `/proc/i8k`.
- Important symbols: `struct smm_regs` models BIOS call registers; `struct dell_smm_ops` abstracts legacy SMM vs WMI transport; `dell_smm_call()` wraps transport, timing, and return validation; `i8k_get_temp()`, `i8k_get_fan_status/speed/type()`, `i8k_set_fan()`, and `i8k_enable_fan_auto_mode()` implement the hardware operations.
- Configuration surface: many module params (`force`, `ignore_dmi`, `fan_mult`, `fan_max`, and under `CONFIG_I8K`, `restricted`, `power_status`); large DMI tables whitelist supported systems, inject per-model config, blacklist buggy fan calls, and enable automatic/manual fan-control opcodes.
- Dependencies: DMI, ACPI/WMI, SMP CPU-0 execution for legacy SMM, hwmon core, thermal cooling devices, procfs under `CONFIG_I8K`.
- Integration role: module init prefers legacy SMM if signature probing works, otherwise registers a WMI driver; `dell_smm_init_hwmon()` pre-discovers valid temp/fan channels and nominal fan-speed tables, then exposes them through the modern hwmon callback API.
- Risks: firmware calls are explicitly slow and buggy on some systems, hence blacklist logic; fan-control semantics vary by model and some BIOSes do not expose current auto/manual mode, so `pwm_enable` may be only partially observable; caching of fan type is intentional because that SMM call is expensive and can destabilize some machines.
- Study notes: hwmon visibility is dynamic (`dell_smm_is_visible()`), keyed off probe-time capability detection and runtime blacklist flags; thermal cooling state is tied to fan state, with values above `i8k_fan_max` treated as auto mode or invalid data.
