# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-disasm.py

Source group: `group-000390-290cd1f3bc85`
Grouped report: `Docs/researches/groups/group-000390-290cd1f3bc85_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-disasm.py`
Large disassembler API exerciser for `gdb.disassembler`. It defines wrappers, many `Disassembler` subclasses, `TestDisassembler` gating on global `current_pc`, result/part constructors, invalid-return and exception cases, `AnalyzingDisassembler` for two-pass read-memory rewriting, and helpers like `remove_all_python_disassemblers`/`add_global_disassembler`. Dependencies are deep on `gdb.disassembler` objects (`DisassembleInfo`, `DisassemblerResult`, part styles, builtin disassembler, architecture registry); major study points are lifecycle invalidation of `DisassembleInfo`, strict buffer-length/type rules for `read_memory`, and the distinction between returning `None`, bad objects, or raising `gdb.GdbError`/`MemoryError`/`RuntimeError`.
