# Research: sources/binutils-gdb/gdb/guile/scm-disasm.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-disasm.c`
- Purpose: provides `arch-disassemble`, returning a Scheme list of instruction alists from either target memory or a caller-supplied seekable port.
- Important symbols: `gdbscm_disassembler` subclasses `gdb_disassembler` and carries Scheme port plus address offset; instruction records are built by `dascm_make_insn` with `address`, `asm`, and `length` keys.
- Dependencies/integration: uses `gdbarch`, `gdb_print_insn`, `gdb_disassembler`, and a Guile-mediated `read_memory_func` so disassemblers can consume bytes from Scheme I/O.
- Risks/study notes: port-backed disassembly assumes seeking and exact reads; `start + size` overflow is explicitly rejected; loop termination depends on instruction lengths returned by the disassembler, so malformed/zero-length results would be important to audit in surrounding GDB code.
