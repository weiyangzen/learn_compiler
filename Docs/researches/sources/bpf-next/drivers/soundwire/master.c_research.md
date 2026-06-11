# Research: sources/bpf-next/drivers/soundwire/master.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/master.c`
- Purpose: Linux device-model wrapper for SoundWire masters plus sysfs property export and generic runtime PM defaults.
- Important symbols/config:
  - Sysfs attributes mirror `bus->prop` fields such as revision, clock-stop modes, max/default clocking, and error threshold.
  - `sdw_master_device_add()` allocates/registers `struct sdw_master_device`, attaches it to `sdw_bus_type`, stores shortcuts in `bus`, and enables autosuspend PM.
  - `sdw_master_device_del()` disables PM and unregisters the device.
- Dependencies/integration:
  - Used by `sdw_bus_master_add()` paths in controller drivers such as Intel and Qualcomm.
- Risks:
  - Property arrays (`clk_freq`, `clk_gears`) are printed directly from `bus->prop`; validity depends on property parsing completing first.
- Study notes: mostly device-model plumbing; the most relevant behavior is that every bus gets a visible `sdw-master-<controller>-<link>` device with standard sysfs.
