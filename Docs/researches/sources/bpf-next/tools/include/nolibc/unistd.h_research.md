# Research: sources/bpf-next/tools/include/nolibc/unistd.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/unistd.h`
- Purpose: provides small POSIX-like utilities on top of nolibc syscalls: `access`, sleep helpers, `tcsetpgrp`.
- Important symbols: `STDIN_FILENO`/`STDOUT_FILENO`/`STDERR_FILENO`, `F_OK`/`R_OK`/`W_OK`/`X_OK`, `_sys_faccessat`, `faccessat`, `access`, `msleep`, `sleep`, `usleep`, `tcsetpgrp`.
- Dependencies: `std.h`, `arch.h`, `types.h`, `sys.h`; also depends on `_sys_select` and `ioctl`.
- Integration role: collects small libc-like helpers that are easy to express with already-exposed syscalls.
- Risks/study notes: `msleep`/`sleep`/`usleep` inherit `_sys_select()`’s timeout-copy behavior, so remaining-time semantics on interruption are likely inaccurate. `tcsetpgrp()` is just an `ioctl(TIOCSPGRP)` convenience wrapper.
