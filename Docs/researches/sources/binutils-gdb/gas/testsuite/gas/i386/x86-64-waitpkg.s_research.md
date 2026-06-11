# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-waitpkg.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-waitpkg.s`
Covers WAITPKG instructions `umonitor`, `umwait`, and `tpause`, including register-width variants and 3-operand spellings, with extra Intel-syntax examples. `_start` and `.intel_syntax noprefix` are enough to drive parser coverage for these recently added instructions. Risk: no negative cases, so malformed operand acceptance would not be caught here.
