# Research: sources/bpf-next/tools/include/uapi/asm-generic/socket.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/uapi/asm-generic/socket.h`
- Purpose: generic socket option constants and time-size-sensitive aliases.
- Important symbols: `SOL_SOCKET`, large `SO_*`/`SCM_*` option set, `SO_TIMESTAMP*`, `SO_RCVTIMEO*`, `SO_SNDTIMEO*`.
- Dependencies: `<linux/posix_types.h>`, `<asm/sockios.h>`, and size macros/types such as `__BITS_PER_LONG`, `time_t`, `__kernel_long_t`.
- Integration role: central userspace socket-option namespace for tool builds that use in-tree UAPI headers.
- Risks/study notes: the public `SO_TIMESTAMP`/timeout aliases depend on whether `time_t` matches kernel long width. That selection is ABI-critical for 32-bit/time64 transitions.
