# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/lla64-fail.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/lla64-fail.s`
Purpose: negative RV64 `lla` case for a value that should not be accepted in this mode/context. With only `.set a, 0xffffffff` then `lla a0, a`, it isolates range/interpretation rules. Risk is backend silently accepting ambiguous 32-bit constants as RV64 locals.
