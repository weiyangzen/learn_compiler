# Research: sources/bpf-next/drivers/pps/pps.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/pps.c`
Purpose: main LinuxPPS core implementing char device API, device registration, fetch/wait semantics, compat ioctl handling, and lookup by cookie. Important symbols: `pps_register_cdev()`, `pps_unregister_cdev()`, `pps_cdev_ioctl()`, `pps_cdev_pps_fetch()`, `pps_lookup_dev()`, `pps_idr`, and `pps_class`.

Dependencies/integration: works with `kapi.c` allocation/event paths, optional kernel-consumer binding from `kc.c`, sysfs groups from `pps_groups`, and RFC 2783-style ioctls. Risks/study notes: `PPS_SETPARAMS` sanitizes writable fields to avoid leaking caller stack bytes later; `pps_lookup_dev()` returns an object without taking a new ref and is only safe until unregister; poll checks `last_fetched_ev` vs `last_ev`, unlike generator core.
