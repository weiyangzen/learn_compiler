# Research: sources/bpf-next/drivers/pps/generators/pps_gen.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/generators/pps_gen.c`
Purpose: PPS generator core providing char-device userspace API, event delivery, device/class management, and registration helpers for generator drivers. Important symbols: `struct pps_gen_device`, `pps_gen_register_source()`, `pps_gen_unregister_source()`, `pps_gen_event()`, ioctl handlers (`PPS_GEN_SETENABLE`, `PPS_GEN_USESYSTEMCLOCK`, `PPS_GEN_FETCHEVENT`), and `pps_gen_register_cdev()`.

Dependencies/integration: generator drivers fill `struct pps_gen_source_info`; this file manages `/dev/pps-genN`, sysfs groups from `pps_gen_groups`, wait queues, fasync, and IDA allocation. Risks/study notes: `pps_gen_cdev_poll()` always returns readable after wait setup instead of checking event freshness, unlike PPS core polling; destruction path splits cleanup between `device_destroy()` and release callback, so lifetime is device-reference driven.
