# Research: sources/bpf-next/tools/include/nolibc/sys/select.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/select.h`
- Purpose: provides `fd_set` macros and a `select()` wrapper implemented via `pselect6`/`pselect6_time64`.
- Important symbols: `FD_SETSIZE` default `256`, `fd_set`, `FD_CLR/FD_SET/FD_ISSET/FD_ZERO`, `_sys_select`, `select`.
- Dependencies: `<linux/time.h>`, `<linux/unistd.h>` for time structs and syscall numbers; NOLIBC syscall layer via `nolibc.h`.
- Integration role: gives nolibc a userspace `select()` API without a separate libc implementation.
- Risks/study notes: `FD_SET`/`FD_CLR` use `1`/`1U` shifts against `unsigned long` storage, which is fragile for bit positions >= 32 on 64-bit. `_sys_select()` copies `timeval` into a local timespec and never writes remaining time back, so callers expecting timeout mutation will not get it.
