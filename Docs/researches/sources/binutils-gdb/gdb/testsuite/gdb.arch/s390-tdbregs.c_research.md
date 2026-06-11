# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-tdbregs.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/s390-tdbregs.c`
Purpose: exercise s390 transactional-execution debug register handling. Important symbols are `my_tbegin`, `my_tend`, `try_transaction`, and `crash_in_transaction`; the inline raw opcodes avoid toolchain dependency on mnemonic support, and the main risk/study point is that the test intentionally faults inside a transaction.
