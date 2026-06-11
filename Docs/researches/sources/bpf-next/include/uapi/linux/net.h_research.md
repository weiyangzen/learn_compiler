# Research: sources/bpf-next/include/uapi/linux/net.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/net.h`
- Purpose: Core socket-syscall numbering and socket-state enum for the generic Linux networking layer.
- Important symbols/deps: Includes `linux/socket.h` and `asm/socket.h`; defines `SYS_SOCKET` through `SYS_SENDMMSG`, `NPROTO`, `socket_state`, and `__SO_ACCEPTCON`.
- Integration/risk/study notes: Mostly historical/ABI glue; syscall-number constants are not the same thing as arch syscall table numbers, but internal dispatch identifiers used in some interfaces.
