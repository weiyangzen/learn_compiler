# Research: sources/bpf-next/include/uapi/linux/switchtec_ioctl.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/switchtec_ioctl.h`
Purpose: userspace ioctl ABI for Microsemi Switchtec PCIe switches. Important symbols: flash partition ids, flash/event info structs, legacy vs current event-summary layouts, event ids/flags, `switchtec_ioctl_event_ctl`, PFF/port mapping struct, and six ioctls for flash/event/port queries; depends on `<linux/types.h>`. Integration role: management utilities inspect firmware partitions and event state and map partitions/PFFs to ports. Risks/study: there is an explicit legacy struct sharing the same ioctl number, partition counts vary by hardware generation, and event flags reserve upper bits.
