# Research: sources/bpf-next/drivers/macintosh/windfarm_pm72.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/macintosh/windfarm_pm72.c`
- Purpose: desktop G5 (`PowerMac7,2`/`7,3`) thermal controller using MPU EEPROM calibration, FCU fans, and optional liquid-cooling pump support.
- Key symbols: split vs combined CPU algorithms (`cpu_fans_tick_split()` / `cpu_fans_tick_combined()`), `cpu_setup_pid()`, `backside_setup_pid()`, `drives_setup_pid()`, `cpu_pid_combined`.
- Dependencies/integration: consumes `wf_get_mpu()`, FCU controls, LM75/AD7417/MAX6690 sensors, and the cpufreq clamp control. It uses wrapper helpers like `wf_sensor_get()` and `wf_control_set()`.
- Risks: notifier handlers store raw sensor/control pointers without visible `wf_get_*()` ref acquisition, so lifetime safety depends on the core and unload assumptions. Slots fan is forced to constant `40%` PWM because no full model is implemented. Like other G5 controllers, overtemp handling can call `machine_power_off()` directly.
