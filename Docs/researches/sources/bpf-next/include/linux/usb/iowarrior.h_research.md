# Research: sources/bpf-next/include/linux/usb/iowarrior.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/iowarrior.h`
- Purpose: userspace ABI header for the IOWarrior USB character driver.
- Important symbols: ioctl numbers `IOW_WRITE`, `IOW_READ`, `IOW_GETINFO`; ABI struct `struct iowarrior_info`.
- Dependencies/integration: meant to stay stable across kernel/userspace boundaries; uses `_IOW/_IOR` and fixed-width integer fields.
- Risks/study notes: comments show backward-compatibility intent with old 2.4 userspace; `serial[9]` is fixed-size, so consumers must not assume NUL-termination beyond what the driver provides.
