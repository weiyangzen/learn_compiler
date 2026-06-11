# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_thermal.c

Source group: `group-002578-192f167af754`
Grouped report: `Docs/researches/groups/group-002578-192f167af754_research.md`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/core_thermal.c`
- Purpose: registers Linux thermal zones and cooling devices for ASIC, module, and gearbox temperatures, with dynamic expansion to active line cards.
- Important symbols: `struct mlxsw_thermal` is the root object; `struct mlxsw_thermal_module` models a module or gearbox thermal zone; `struct mlxsw_thermal_cooling_device` wraps PWM-controlled fan channels; `mlxsw_thermal_*_temp_get()` query hardware temperatures; `mlxsw_thermal_set_cur_state()` writes PWM duty.
- Configuration: hard-coded trip templates in `default_thermal_trips` and `default_thermal_module_trips`; cooling mappings are in `default_cooling_states`; poll interval switches between `MLXSW_THERMAL_POLL_INT` and `MLXSW_THERMAL_SLOW_POLL_INT` based on `bus_info->low_frequency`.
- Dependencies: Linux thermal framework, `core.h`, `core_env.h`, and the same linecard event API used by hwmon. Uses `MFCR`, `MFSC`, `MFSL`, `MTMP`, and `MGPIR` registers.
- Integration role: one global thermal zone named `mlxsw` covers ASIC temperature, separate thermal zones are created per module / gearbox, and fan PWM channels are exported as cooling devices named `mlxsw_fan`. Linecard hotplug adds/removes thermal zones dynamically.
- Risks: `mlxsw_thermal_set_cur_state()` clamps to a minimum state of 2, so callers cannot actually command “off” even though max/min state API exposes `0..10`; external cooling device binding is allowed by type string match alone for `"mlxreg_fan"` and `"emc2305"`.
- Study notes: module and gearbox zones reuse the same thermal binding model as ASIC zones but differ in trip defaults. Main-board and linecard objects share the same flex-array layout pattern as hwmon.
