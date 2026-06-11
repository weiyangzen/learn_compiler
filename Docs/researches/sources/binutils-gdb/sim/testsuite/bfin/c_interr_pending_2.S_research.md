# Research: sources/binutils-gdb/sim/testsuite/bfin/c_interr_pending_2.S

Source group: `group-000649-abdaa8a5b645`
Grouped report: `Docs/researches/groups/group-000649-abdaa8a5b645_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_interr_pending_2.S`
Purpose: tests software interrupts raised while interrupts are disabled, then serviced after `STI`; `RAISE 8` and `RAISE 9` should increment `R4`/`R5` only after reenabling. Important symbols are the full EVT bootstrap, supervisor/user-mode scaffolding (`STARTUSER` exists but execution jumps to `STARTSUP`), `I8HANDLE`, and `I9HANDLE`; dependencies are `gen_int.inc`, `std.inc`, `selfcheck.inc`, and `testutils.inc`, and the main risk is ordering sensitivity between `CLI`/`STI`, `SSYNC`, multiply instructions, and deferred interrupt delivery.
