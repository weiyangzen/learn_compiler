# Research: sources/bpf-next/arch/mips/include/uapi/asm/socket.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/socket.h`
- Purpose: MIPS socket option UAPI definitions for `setsockopt`, `getsockopt`, and socket timestamp/timeouts.
- Important symbols: `SOL_SOCKET`, large `SO_*` option table, `SCM_*` aliases, old/new timestamp/timeo option numbers, userland `SO_TIMESTAMP*`/`SO_RCVTIMEO` selection logic.
- Dependencies/integration: includes `linux/posix_types.h` and `asm/sockios.h`; the `__BITS_PER_LONG`, `time_t`, `__kernel_long_t` logic is part of y2038-compatible userspace ABI selection.
- Risks/study notes: the conditional remapping of old/new timeout/timestamp options is easy ABI footgun territory on 32-bit userspace.
