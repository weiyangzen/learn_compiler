# Research: sources/bpf-next/drivers/zorro/zorro-driver.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/zorro-driver.c`
- Purpose: bus/driver glue for Zorro devices: ID matching, driver registration, core probe/remove dispatch, and uevent generation.
- Dependencies/integration: exports `zorro_register_driver()`, `zorro_unregister_driver()`, and `zorro_bus_type`; integrates with the generic driver core through `driver_register()` / `bus_register()`. Study note: modalias and slot metadata are published in `zorro_uevent()`, which is the key path for module autoloading.
