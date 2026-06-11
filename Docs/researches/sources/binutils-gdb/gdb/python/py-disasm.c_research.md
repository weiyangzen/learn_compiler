# Research: sources/binutils-gdb/gdb/python/py-disasm.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-disasm.c`
- Implements the Python disassembler bridge: `gdb.disassembler.DisassembleInfo`, `DisassemblerResult`, abstract `DisassemblerPart`, and concrete text/address part objects, plus the C++ hook `gdbpy_print_insn`.
- Important mechanics: global fast-path flag `python_print_insn_enabled`; `gdbpy_disassembler` adapts libopcodes callbacks into Python-visible parts; `scoped_invalidate_disasm_info` invalidates all copied `DisassembleInfo` objects after a request; `builtin_disassemble` routes back into native disassembly with overridable memory reads.
- Dependencies: libopcodes `disassemble_info`, GDB architecture/progspace/printing, Python buffer protocol, exception translation, `_gdb.disassembler` module creation.
- Integration role: extensibility point allowing Python to fully replace or augment instruction rendering while still delegating to the built-in disassembler when desired.
- Risks/study notes: lifetime/validity is intentionally short; caching `DisassembleInfo` outside the callback yields invalid objects. `read_memory_func` stores non-`MemoryError` Python exceptions for later restoration. Visible defect risk: `disasm_text_part_object_type.tp_basicsize` is set to `sizeof (disasm_text_part_object_type)` instead of `sizeof (disasm_text_part_object)`, which looks like a layout bug in object allocation metadata.
