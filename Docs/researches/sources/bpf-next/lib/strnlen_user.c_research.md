# Research: sources/bpf-next/lib/strnlen_user.c

Source group: `group-003982-01f7dcbc0e72`
Grouped report: `Docs/researches/groups/group-003982-01f7dcbc0e72_research.md`

## `sources/bpf-next/lib/strnlen_user.c`
- Purpose: measure user string length including terminating NUL, with fault handling and bounded probing.
- Important symbols: `do_strnlen_user()` and exported `strnlen_user()`.
- Dependencies/config: same user-access machinery and word-at-a-time zero detection family as `strncpy_from_user.c`.
- Integration role: legacy/helper API for callers that insist on measuring user strings before copying.
- Risks: the file itself warns this API is usually a bad idea because userspace can change the string concurrently. Return convention is nonstandard: `0` on exception, `count+1` if too long, otherwise length including NUL.
- Study notes: unlike `strncpy_from_user()`, aligned probing may overshoot the exact user-supplied max within a machine word, so callers must compare `> count`, not `== count+1` only.
