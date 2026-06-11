# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_mon.c

Source group: `group-002646-60131ea31efe`
Grouped report: `Docs/researches/groups/group-002646-60131ea31efe_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_mon.c`

- Purpose: Siena MCDI-backed hardware monitoring support. It translates firmware sensor inventory/readings into hwmon sysfs attributes and logs asynchronous sensor fault events.
- Important symbols/configuration:
  - Sensor taxonomy: `enum efx_hwmon_type`, `efx_hwmon_unit[]`, and `efx_mcdi_sensor_type[]` map MC sensor IDs to labels, units, hwmon class, and optional port affinity.
  - Event-side reporting: `sensor_status_names[]`, `efx_siena_mcdi_sensor_event()`.
  - Optional hwmon implementation under `CONFIG_SFC_SIENA_MCDI_MON`.
  - Runtime state: `struct efx_mcdi_mon_attribute`; cached DMA-backed snapshot in `struct efx_mcdi_mon`.
  - Core functions: `efx_mcdi_mon_update()`, `efx_mcdi_mon_get_entry()`, sysfs readers (`show_value`, `show_limit`, `show_alarm`, `show_label`), `efx_mcdi_mon_add_attr()`, `efx_siena_mcdi_mon_probe()`, `efx_siena_mcdi_mon_remove()`.
- Dependencies:
  - Uses the MCDI RPC layer from `mcdi.h`/`mcdi.c` and sensor protocol definitions from `mcdi_pcol.h`.
  - Integrates with kernel hwmon/sysfs APIs, DMA buffer allocation helpers (`efx_siena_alloc_buffer` / `free_buffer`), mutexes, and jiffies-based cache timing.
  - Port filtering depends on `efx_port_num(efx)`.
- Integration role:
  - Probe queries paged `MC_CMD_SENSOR_INFO`, counts present sensors, allocates a DMA buffer sized for `READ_SENSORS`, and synthesizes a dynamic sysfs attribute set per detected sensor.
  - Reads are cached for one second to reduce MCDI traffic; values come from the DMA snapshot filled by firmware.
  - The naming logic converts firmware sensor types into standard-ish hwmon files like `temp1_input`, `fan1_alarm`, `in0_max`, `power1_input`, plus labels where available.
- Risks:
  - Sensor enumeration is page/mask-driven and easy to misread: `i` indexes the DMA value array, while `type` tracks the firmware sensor ID across pages.
  - Unknown sensor types are tolerated, but only with generic naming and no semantic conversion.
  - Unit conversion is selective: temperature becomes millidegrees C, power becomes microwatts, others are passed through as firmware units.
  - Cached DMA contents are reused if updated within one second; stale values are possible if a caller expects immediate freshness.
  - Attribute count is pessimistically preallocated (`6 * n_sensors`); logic assumes this upper bound remains valid for all emitted attributes.
- Study notes:
  - Read `efx_siena_mcdi_mon_probe()` carefully; it contains the discovery algorithm, port filtering, threshold extraction, and sysfs schema generation.
  - `efx_siena_mcdi_sensor_event()` is independent of hwmon registration and provides the fast path for firmware-originated warning/fatal logging.
