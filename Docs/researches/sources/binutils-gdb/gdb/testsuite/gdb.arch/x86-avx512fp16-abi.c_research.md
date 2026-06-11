# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/x86-avx512fp16-abi.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/x86-avx512fp16-abi.c`
Purpose: ABI testcase for `_Float16` and `_Float16 _Complex` parameter/return handling. `square` and `plus` provide scalar and complex cases, and `main` forces both call sites; study note is that GDB is expected to understand calling convention and value printing, not merely register contents.
