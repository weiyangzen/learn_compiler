# Research: sources/bpf-next/lib/math/int_log.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/int_log.c`
- Purpose: fixed-point base-2 and base-10 logarithms for `u32` values.
- Important symbols/configuration: `logtable[256]` plus interpolation drive `intlog2()`, which returns `log2(value) * 2^24`; `intlog10()` derives from `intlog2()` using a fixed multiplier constant.
- Dependencies: `fls`, warnings via `WARN_ON`, and kernel types/export support.
- Integration role: lightweight integer log helper for code that cannot use floating point.
- Risks/study notes: `value == 0` is treated as invalid and returns `0` after warning; tests explicitly accept approximation error, so callers should treat outputs as fixed-point approximations, not exact logs.
