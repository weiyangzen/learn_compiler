# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-disasm.c

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-disasm.c`
Tiny disassembly target with a dedicated breakpoint location inside `test()` using inline `asm("nop")`. It exists to give the Python disassembler hooks predictable instructions and a known PC; architecture-specific encoding of `nop` is the main portability factor.
