# Research: sources/bpf-next/arch/s390/boot/als.c

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/boot/als.c`
- Purpose: early boot check that required architectural facilities are present on the current s390 machine.
- Important symbols: `als[]` encodes required facility bits; `print_missing_facilities()` prints missing facility numbers in decimal while keeping output line-bounded; `verify_facilities()` calls `__stfle()` and halts via `facility_mismatch()` if requirements are unmet.
- Dependencies: facility bitmaps, CPU ID helpers, low-level boot printing, and `disabled_wait()`.
- Integration/risk/study notes: this is early hardware gating; message formatting is handcrafted because normal runtime infrastructure is unavailable.
