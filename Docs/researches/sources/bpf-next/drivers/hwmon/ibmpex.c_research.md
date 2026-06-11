# Research: sources/bpf-next/drivers/hwmon/ibmpex.c

Source group: `group-001885-2bec64a69f0d`
Grouped report: `Docs/researches/groups/group-001885-2bec64a69f0d_research.md`

## `sources/bpf-next/drivers/hwmon/ibmpex.c`
- Purpose: IPMI hwmon driver for IBM PowerExecutive sensors, discovering BMC-exposed power and temperature sensors and exporting current/low/high readings plus a reset hook for high/low history.
- Important symbols/config: protocol opcodes (`PEX_GET_VERSION`, `PEX_GET_SENSOR_COUNT`, `PEX_GET_SENSOR_NAME`, `PEX_GET_SENSOR_DATA`); sensor typing is inferred by ASCII signatures (`"pwr"`/`"tem"` and `"AC"` for watt scaling); `struct ibmpex_sensor_data` holds `values[3]` and dynamically created sysfs attrs.
- Dependencies/integration: attaches directly to the BMC device discovered by the IPMI SMI watcher, registers that BMC as a hwmon device, and creates files like `tempX_input[_lowest|_highest]` or `powerX_average[...]`.
- Risks/study notes: waits use `wait_for_completion()` with no timeout, so a lost IPMI response can block indefinitely; like `ibmaem`, the completion is only initialized once in the visible code; `ibmpex_find_sensors()` continues past name-query failures, so exported sensor numbering depends on successful probes, not raw sensor IDs.
