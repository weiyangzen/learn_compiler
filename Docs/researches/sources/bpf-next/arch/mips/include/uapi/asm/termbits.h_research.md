# Research: sources/bpf-next/arch/mips/include/uapi/asm/termbits.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/termbits.h`
- Purpose: defines MIPS termios bitfields and termios structure layouts.
- Important symbols: `struct termios`, `termios2`, `ktermios`, `NCCS`, `V*` control indices, `I*`/`O*`/`C*`/`L*` flag bits, baud constants, `TCSANOW/TCSADRAIN/TCSAFLUSH`.
- Dependencies/integration: extends `asm-generic/termbits-common.h`; forms the UAPI contract for tty ioctl handling.
- Risks/study notes: `tcflag_t` is `unsigned int`; `NCCS` is 23; both are ABI-significant. `BOTHER` shares `CBAUDEX`, so userspace parsing must follow Linux semantics.
