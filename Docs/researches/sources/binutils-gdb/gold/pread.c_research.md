# Research: sources/binutils-gdb/gold/pread.c

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/pread.c`

Purpose: compatibility shim for systems without native `pread(2)`, used only when `config.h` says `pread` is absent.

Important symbols/configuration:
- `extern ssize_t pread(int, void*, size_t, off_t);` declares the replacement.
- `pread(...)` is implemented as `lseek(fd, offset, SEEK_SET)` followed by `read(fd, buf, count)`.

Dependencies:
- `config.h` controls whether this file is compiled.
- Uses POSIX `lseek`, `read`, `off_t`, `ssize_t`.

Integration role:
- Lets gold build on older/limited platforms while preserving the call surface expected elsewhere in the linker.

Risks:
- Explicitly not behavior-equivalent to real `pread`: it does not preserve the file descriptor’s current offset, so concurrent/shared-fd reads are unsafe.
- No retry handling for partial reads or `EINTR`; behavior is only as strong as the raw `read`.

Study notes:
- This is strictly a portability fallback, not a full emulation layer.
- Any caller assuming atomic offset-independent reads must rely on build-time exclusion of this file on platforms with real `pread`.
