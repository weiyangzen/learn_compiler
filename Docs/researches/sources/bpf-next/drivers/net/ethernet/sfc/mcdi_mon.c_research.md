# Research: sources/bpf-next/drivers/net/ethernet/sfc/mcdi_mon.c

Source group: `group-002642-0ac9d5351d29`
Grouped report: `Docs/researches/groups/group-002642-0ac9d5351d29_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_mon.c`
- Purpose: sensor event reporting and optional `hwmon` sysfs export for firmware-provided board/PHY temperature, voltage, current, fan, and power telemetry.
- Important symbols/config:
  - Sensor taxonomy: `enum efx_hwmon_type`, `efx_mcdi_sensor_type[]`, `sensor_status_names[]`.
  - Event path: `efx_mcdi_sensor_event()` logs asynchronous sensor alarms from MCDI events.
  - `CONFIG_SFC_MCDI_MON` block implements polling/sysfs:
    - `struct efx_mcdi_mon_attribute`
    - `efx_mcdi_mon_update`, `efx_mcdi_mon_get_entry`
    - show handlers for value/limit/alarm/label
    - `efx_mcdi_mon_probe` and `efx_mcdi_mon_remove`
- Dependencies:
  - Uses `MC_CMD_SENSOR_INFO`, `MC_CMD_READ_SENSORS`, a DMA buffer owned by the NIC, Linux `hwmon`, sysfs, and mutex/jiffies caching.
  - Port filtering relies on `efx_port_num(efx)`.
- Integration role:
  - Converts firmware sensor inventory into standard Linux `hwmon` attributes and logs critical sensor state changes through the netdev.
- Risks:
  - Sensor metadata is firmware-driven; short responses or unknown sensor IDs degrade to generic handling or `-EIO`.
  - Cache lifetime is 1 second; rapid sensor changes are intentionally coalesced.
  - Some “cooling” sensors are exposed as `fan*`, even when the label suggests heatsinks rather than literal fans.
- Study notes:
  - The probe flow first paginates sensor inventory, sizes a DMA buffer for values, then synthesizes sysfs attributes from thresholds and labels.
  - Unit conversion is selective: temperature to millidegrees, power to microwatts; other values remain raw protocol units.
