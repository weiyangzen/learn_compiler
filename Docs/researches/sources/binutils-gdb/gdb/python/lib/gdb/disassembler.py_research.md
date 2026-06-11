# Research: sources/binutils-gdb/gdb/python/lib/gdb/disassembler.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/disassembler.py`
- Purpose: Python-facing registration layer for custom disassemblers backed by `_gdb.disassembler` C++ support.
- Important symbols/config: `_disassemblers_dict` maps architecture name or `None` (global fallback) to `Disassembler` instances; `register_disassembler` updates the map and toggles `_gdb.disassembler._set_enabled`; `_print_insn` is the lookup entrypoint used by GDB.
- Dependencies/integration/risks: re-exports `_gdb.disassembler` ABI symbols and defines `maintenance info python-disassemblers`; architecture matching is by `arch.name()` string, so naming must align exactly with GDB’s architecture identifiers.
