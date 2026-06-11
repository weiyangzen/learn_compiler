# Research: sources/bpf-next/drivers/watchdog/watchdog_core.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/watchdog_core.c`
Core watchdog subsystem registration/orchestration code: validates `watchdog_device` instances, allocates stable IDs, registers char devices via `watchdog_dev_register()`, and installs optional reboot/restart/PM notifiers based on `wdd->status` and supported ops. The most important entry points are `watchdog_init_timeout()`, `watchdog_set_restart_priority()`, `watchdog_register_device()`, `watchdog_unregister_device()`, and `devm_watchdog_register_device()`, plus the deferred-registration mechanism used before miscdev initialization. Integration role is central for all modern drivers in this set; study risks are policy interactions such as `stop_on_reboot`, dependence on drivers supplying valid `start/stop/restart` ops and timeout ranges, and the fallback ID retry path when `watchdog0` collides with a legacy driver.
