# Research: sources/bpf-next/include/uapi/asm-generic/socket.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/socket.h`
Purpose: generic socket-option number registry for `getsockopt`/`setsockopt`, including time64 transition aliases.

- Important symbols/config: `SOL_SOCKET`; many `SO_*` options through `SO_INQ`; SCM aliases like `SCM_WIFI_STATUS`, `SCM_TXTIME`, `SCM_DEVMEM_LINEAR`; old/new timestamp and timeout option numbers; userspace alias macros `SO_TIMESTAMP`, `SO_RCVTIMEO`, etc. selected by word size / `time_t` size.
- Dependencies: `linux/posix_types.h`, `asm/sockios.h`; userspace alias logic also depends on `__BITS_PER_LONG`, `__kernel_long_t`, `time_t`.
- Integration role: shared ABI numbering for all socket families and libc wrappers, plus compat-safe selection of old vs new time-bearing sockopts.
- Risks: many numbers are arch-conditional (`SO_PASSCRED` block). The `sizeof(time_t)` ternary macros are ABI-sensitive and can differ between libc models (notably x32/ILP32).
- Study notes: separate “number assignment” from “userspace alias chosen for y2038-safe layout”.
