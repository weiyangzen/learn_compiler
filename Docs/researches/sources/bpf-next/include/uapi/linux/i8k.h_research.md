# Research: sources/bpf-next/include/uapi/linux/i8k.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/i8k.h`
Purpose: Dell laptop SMM BIOS ioctl/procfs interface.
Important symbols: `I8K_PROC`, `I8K_PROC_FMT`, ioctl constants `I8K_BIOS_VERSION` through `I8K_SET_FAN`, fan IDs/speeds, volume-key bits, and AC/battery constants.
Dependencies/integration: Standalone header for the `i8k` driver’s procfs/ioctl userspace.
Risks/study notes: Comments explicitly mark some ioctls as broken-size historical ABIs, so callers cannot trust nominal payload meanings from the `_IOR` type alone.
