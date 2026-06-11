# Research: sources/bpf-next/include/uapi/linux/edd.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/edd.h`
- UAPI for BIOS Enhanced Disk Drive Services boot data: fixed boot-parameter addresses/constants, feature flags, and tightly packed structs `edd_device_params`, `edd_info`, and `edd` describing bus/interface/device paths and MBR signatures.
- The comments make size/layout sensitivity explicit because early x86 boot code populates these fields directly; study the packed unions and boot-param offsets carefully, since any structure drift is ABI-breaking for firmware/bootloader handoff.
