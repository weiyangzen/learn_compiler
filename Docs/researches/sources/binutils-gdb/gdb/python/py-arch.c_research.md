# Research: sources/binutils-gdb/gdb/python/py-arch.c

Source group: `group-000341-4c406579dad9`
Grouped report: `Docs/researches/groups/group-000341-4c406579dad9_research.md`

## `sources/binutils-gdb/gdb/python/py-arch.c`
- Implements `gdb.Architecture`, a cached Python wrapper around `gdbarch*`, with conversion helpers `arch_object_to_gdbarch`, `gdbarch_to_arch_object`, and validity guard `ARCHPY_REQUIRE_VALID`.
- Main API: `name()`, `disassemble()`, `registers()`, `register_groups()`, `integer_type()`, `void_type()`, plus `gdbpy_all_architecture_names()`. `disassemble()` returns dicts with `"addr"`, `"asm"`, `"length"`.
- Dependencies: `gdbarch`, BFD arch info, builtin types, register iterators, `gdb_print_insn`, Python helper wrappers from `python-internal.h`.
- Integration role: architecture bridge for Python scripts, reused by disassembly and type construction paths.
- Risks/study notes: `disassemble()` assumes `gdb_print_insn` advances PC; a zero-length instruction would stall the loop. Integer type support is limited to hardcoded bit widths.
