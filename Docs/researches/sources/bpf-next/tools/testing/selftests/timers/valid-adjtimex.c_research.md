# Research: sources/bpf-next/tools/testing/selftests/timers/valid-adjtimex.c

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/timers/valid-adjtimex.c`
Purpose: validates `adjtimex` handling for frequency adjustment and `ADJ_SETOFFSET`, including valid, clamped, and invalid inputs. Important symbols: `clock_adjtime()` syscall wrapper, `validate_freq()`, `set_offset()`, `set_bad_offset()`, and the frequency tables `valid_freq`, `outofrange_freq`, `invalid_freq`. Dependencies/integration: kernel `adjtimex`/`clock_adjtime`, `include/vdso/time64.h`, and kselftest exit flow. Risks/study notes: it deliberately changes time state and frequency, only partially restores state (`freq=0`), and mixes “out of range but accepted/clamped” with “truly invalid” cases.
