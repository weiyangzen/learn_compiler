# Research: sources/bpf-next/include/linux/pps_gen_kernel.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pps_gen_kernel.h`
Kernel API for PPS generator devices rather than PPS timestamp sources. It defines `pps_gen_source_info`, `pps_gen_device`, max source count, sysfs group export, and register/unregister/event APIs. Dependencies include the PPS generator UAPI, cdev, and device model; integration is as a char-device-facing generator subsystem with optional system-clock backing. Risks are similar to other char-device subsystems: ownership via `info->owner`, event sequencing, and keeping enable/state transitions coherent.
