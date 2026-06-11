# Research: sources/bpftrace/src/stdlib/include/linux/openat2.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/openat2.h`
- Purpose: UAPI for `openat2(2)` argument struct and path-resolution restriction flags.
- Important symbols: `struct open_how` with `flags`, `mode`, `resolve`; resolve bits `RESOLVE_NO_XDEV`, `RESOLVE_NO_MAGICLINKS`, `RESOLVE_NO_SYMLINKS`, `RESOLVE_BENEATH`, `RESOLVE_IN_ROOT`, `RESOLVE_CACHED`.
- Dependencies: `linux/types.h`.
- Integration role: precise ABI contract for safer pathname resolution than legacy `openat(2)`, and included by `linux/fcntl.h`.
- Risks/study notes: comments make strictness explicit: invalid `flags` are errors, and `mode` must be zero unless creation/tmpfile semantics apply.
