# Research: sources/binutils-gdb/gdb/python/py-instruction.h

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-instruction.h`
- Purpose: declares the accessor for the lazily initialized `gdb.Instruction` Python type.
- Important symbols: `py_insn_get_insn_type()`.
- Dependencies: `python-internal.h`.
- Integration role: lightweight header boundary so other code can request the ready-to-use instruction type without duplicating init logic.
- Risks: callers must handle `nullptr` on `PyType_Ready` failure.
- Study notes: the header documents the retry-on-failure contract explicitly; that contract explains the lazy init pattern in `py-instruction.c`.
