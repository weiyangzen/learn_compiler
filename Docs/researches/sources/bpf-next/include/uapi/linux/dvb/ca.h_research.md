# Research: sources/bpf-next/include/uapi/linux/dvb/ca.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dvb/ca.h`
- Conditional-access UAPI for DVB: `ca_slot_info`, `ca_descr_info`, `ca_caps`, `ca_msg`, and `ca_descr`, plus ioctls for slot capabilities, CAM messaging, and descrambler key programming.
- This integrates CI/CAM and built-in descrambler hardware; study the slot/descrambler type bitmaps and note the fixed 256-byte CAM message buffer and legacy typedef aliases for non-kernel userspace.
