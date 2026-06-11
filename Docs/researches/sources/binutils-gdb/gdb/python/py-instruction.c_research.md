# Research: sources/binutils-gdb/gdb/python/py-instruction.c

Source group: `group-000342-c848eacd53b2`
Grouped report: `Docs/researches/groups/group-000342-c848eacd53b2_research.md`

## `sources/binutils-gdb/gdb/python/py-instruction.c`
- Purpose: defines the abstract Python `gdb.Instruction` type used as a base for instruction objects.
- Important symbols: `py_insn_type` is lazily initialized; `py_insn_getter` raises `NotImplementedError` for abstract properties; `py_insn_get_insn_type` fills `tp_name`, `tp_doc`, `tp_getset`, `tp_basicsize`, and calls `gdbpy_type_ready`.
- Dependencies: only `py-instruction.h`/`python-internal.h` type machinery.
- Integration role: provides a shared abstract ABI surface (`pc`, `data`, `decoded`, `size`) for other instruction-producing Python bindings.
- Risks: getters are intentionally unusable unless subclasses override them; lazy initialization resets `tp_new` on failure to allow retry, which matters for initialization ordering.
- Study notes: this is a type-definition file, not an instruction-decoding implementation.
