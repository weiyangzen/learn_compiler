# Research: sources/bpf-next/drivers/usb/typec/altmodes/nvidia.c

Source group: `group-003460-e914d0c39e46`
Grouped report: `Docs/researches/groups/group-003460-e914d0c39e46_research.md`

## `sources/bpf-next/drivers/usb/typec/altmodes/nvidia.c`
- Purpose: thin NVIDIA VirtualLink altmode wrapper delegating to the DisplayPort altmode implementation.
- Important symbols: `nvidia_altmode_probe()`, `nvidia_altmode_remove()`, `nvidia_altmode_driver`.
- Dependencies: `USB_TYPEC_NVIDIA_VLINK_SID`, Type-C altmode APIs, and `displayport.h`.
- Integration role: binds to NVIDIA’s SVID and reuses DP altmode behavior for supported devices.
- Risk/study note: this file intentionally contains almost no protocol logic; it is an SVID gate plus delegation layer.
