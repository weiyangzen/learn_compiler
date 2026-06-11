# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sysfs.c

Source group: `group-002522-a61b001cc953`
Grouped report: `Docs/researches/groups/group-002522-a61b001cc953_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_sysfs.c`
- Purpose: exposes thermal sensor data through Linux hwmon/sysfs for supported adapters.
- Important symbols: show callbacks `ixgbe_hwmon_show_{location,temp,cautionthresh,maxopthresh}`; attribute builder `ixgbe_add_hwmon_attr`; entry/exit hooks `ixgbe_sysfs_init` and `ixgbe_sysfs_exit`.
- Dependencies/config: depends on `adapter->hw.mac.ops.init_thermal_sensor_thresh` and `get_thermal_sensor_data`; uses devm-managed hwmon registration and a driver-owned `hwmon_buff`/`hwmon_attr` structure layout not shown here.
- Integration role: converts ixgbe thermal sensor state into standard hwmon files like `tempN_input`, `tempN_label`, `tempN_max`, `tempN_crit`.
- Risks: cleanup stub `ixgbe_sysfs_del_adapter` is empty, relying on devm for teardown; each show callback refreshes sensor data via MAC ops, so read cost depends on that implementation; absence of sensors silently disables the interface.
- Study notes: the file is small and mostly declarative. The key path is `init_thermal_sensor_thresh` populating `thermal_sensor_data`, then `ixgbe_add_hwmon_attr` mapping it to sysfs naming conventions.
