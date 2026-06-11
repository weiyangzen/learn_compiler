# Research: sources/bpf-next/include/uapi/linux/hpet.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/hpet.h`
Purpose: UAPI for HPET timer character-device control.
Important symbols: `struct hpet_info`, `HPET_INFO_PERIODIC`, ioctls `HPET_IE_ON/OFF`, `HPET_INFO`, `HPET_EPI/DPI`, `HPET_IRQFREQ`, and `MAX_HPET_TBS`.
Dependencies/integration: Includes `<linux/compiler.h>` only; intended for `/dev/hpet`-style interfaces.
Risks/study notes: Uses `unsigned long` in ABI struct and ioctl payloads, so 32/64-bit userspace compatibility needs care.
