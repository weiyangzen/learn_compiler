# Research: sources/bpf-next/include/uapi/linux/gpib_ioctl.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/gpib_ioctl.h`
Purpose: ioctl argument structs and ioctl number assignments for Linux GPIB device control.
Important symbols: Request structs such as `gpib_read_write_ioctl`, `gpib_wait_ioctl`, `gpib_board_info_ioctl`, `gpib_ppoll_config_ioctl`, and enum `gpib_ioctl` defining `IBRD`, `IBWRT`, `IBWAIT`, `IBRSP`, `IBONL`, etc.
Dependencies/integration: Includes `<asm/ioctl.h>` and `<linux/types.h>`; meant for character-device control paths that use status/flag definitions from `gpib.h`.
Risks/study notes: Several structs expose raw user pointers as `__u64`, so 32/64-bit compatibility is important. Bitfields inside `gpib_board_info_ioctl` and `gpib_ppoll_config_ioctl` are compiler-layout-sensitive and worth extra ABI scrutiny.
