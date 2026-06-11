# Research: sources/bpf-next/drivers/hwmon/pmbus/pmbus_core.c

Source group: `group-001895-546a1a2f191c`
Grouped report: `Docs/researches/groups/group-001895-546a1a2f191c_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/pmbus_core.c`
- Purpose: Main PMBus framework implementation: page/phase management, SMBus access wrappers, format conversion, sysfs/hwmon attribute creation, optional regulator integration, IRQ fault handling, and debugfs support.
- Important symbols/config: `struct pmbus_data` is the runtime hub; `_pmbus_read_*`/`_pmbus_write_*` wrap chip callbacks plus fallback logic; conversion helpers (`pmbus_reg2data_*`, `pmbus_data2reg_*`) implement direct/linear/VID/IEEE754 transforms; `pmbus_do_probe()` orchestrates init, capability discovery, hwmon registration, regulator registration, IRQ setup, and debugfs.
- Dependencies/integration: Every chip driver ultimately feeds a `pmbus_driver_info` here. The core depends on PMBus callback contracts from `pmbus.h`, Linux hwmon/regulator/thermal/debugfs subsystems, and SMBus page/phase access discipline.
- Risks/study notes: This file defines many implicit behavioral contracts that chip drivers exploit, especially fallback-on-`-ENODATA`, VOUT linear16 assumptions, and per-page status clearing. Sensor attribute exposure is dynamic and can trigger real device reads/writes during probing and alarm handling.
