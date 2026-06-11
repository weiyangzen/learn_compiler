# Research: sources/bpf-next/include/linux/power/bq27xxx_battery.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/bq27xxx_battery.h`
Declares chip IDs for many TI fuel-gauge variants, bus access callbacks, cache/layout structures, the main `bq27xxx_device_info`, and setup/update/teardown entry points plus PM ops export. Dependencies include power_supply, delayed work, mutexes, and device model. Integration role is the common internal contract for bq27xxx transport drivers and the battery power-supply implementation; risks are variant-specific behavior hidden behind a large chip enum, transport callback correctness, and cache synchronization around `removed`/`last_update`/workqueue state.
