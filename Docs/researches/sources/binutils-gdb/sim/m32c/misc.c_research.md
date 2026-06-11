# Research: sources/binutils-gdb/sim/m32c/misc.c

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/misc.c`
Small utilities: `bcd2int`, `int2bcd`, and `comma`. `comma` returns pointers into a rotating static buffer pool, which is convenient for debug prints but not thread-safe or reentrant. Integration role is purely support code for trace/stat output and any BCD-oriented instruction helpers elsewhere.
