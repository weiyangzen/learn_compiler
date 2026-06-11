# Research: sources/bpf-next/tools/include/nolibc/sys/sysmacros.h

Source group: `group-004421-0353b54b6902`
Grouped report: `Docs/researches/groups/group-004421-0353b54b6902_research.md`

## `sources/bpf-next/tools/include/nolibc/sys/sysmacros.h`
- Purpose: provides `makedev`, `major`, and `minor` helpers for device number encoding/decoding.
- Important symbols: `__nolibc_makedev`, `__nolibc_major`, `__nolibc_minor`, and macro aliases.
- Dependencies: `../std.h` for `dev_t`.
- Integration role: supports translation code such as `stat.h` when reconstructing `st_dev`/`st_rdev`.
- Risks/study notes: correctness depends on matching Linux device-number bit layout exactly; this is ABI-sensitive utility code, not generic arithmetic.
