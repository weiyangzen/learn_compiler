# Research: sources/bpf-next/include/linux/time64.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/time64.h`
- Purpose: core 64-bit kernel time types, limits, validation, arithmetic, and conversions.
- Important symbols: `time64_t`, `timespec64`, `itimerspec64`, bounds `TIME64_MAX/MIN`, `KTIME_MAX/MIN`, `TIME_SETTOD_SEC_MAX`; helpers `timespec64_equal/compare/add/sub/valid*`, `timespec64_to_ns()`, `timespec64_add_ns()`, extern normalization/conversion functions.
- Dependencies: math helpers, VDSO time64 definitions, UAPI time constants.
- Integration role: foundational type layer for nearly all modern kernel timekeeping and syscall timestamp handling.
- Risks/study notes: validation helpers intentionally separate “syntactically valid,” “ktime-safe,” and “settimeofday-safe”; saturation behavior in `timespec64_to_ns()` prevents overflow but can hide extreme inputs if callers expect strict failure.
