# Research: sources/binutils-gdb/gdb/features/s390-te-linux64.c

Source group: `group-000306-be6031ec3e8e`
Grouped report: `Docs/researches/groups/group-000306-be6031ec3e8e_research.md`

## `sources/binutils-gdb/gdb/features/s390-te-linux64.c`
Generated 31-bit-on-z/Architecture Linux description with TDB trace registers but no vector or guarded-storage support. It layers Linux `orig_r2`/`last_break`/`system_call` over split core, access, FPR, and then appends the `org.gnu.gdb.s390.tdb` feature. Integration role is a mid-tier feature profile between plain Linux and vector-enabled variants. Risk is feature-profile confusion; this target and the `tevx` one differ only by appended features, not architecture.
