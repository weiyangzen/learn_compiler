# Research: sources/binutils-gdb/gdb/gnu-v2-abi.c

Source group: `group-000312-b6eb4dd60fbd`
Grouped report: `Docs/researches/groups/group-000312-b6eb4dd60fbd_research.md`

## `sources/binutils-gdb/gdb/gnu-v2-abi.c`
- Purpose: implements GDB C++ ABI hooks for the legacy GNU G++ v2 ABI.
- Important symbols/configuration: ABI name recognizers (`gnuv2_is_destructor_name`, `gnuv2_is_constructor_name`, `gnuv2_is_vtable_name`, `gnuv2_is_operator_name`); virtual dispatch recovery (`gnuv2_virtual_fn_field`); RTTI lookup (`gnuv2_value_rtti_type`); virtual-base matching and offset computation (`vb_match`, `gnuv2_baseclass_offset`); `init_gnuv2_ops` fills `cp_abi_ops`, and `INIT_GDB_FILE (gnu_v2_abi)` registers it.
- Dependencies: symbols/types/values (`symtab.h`, `gdbtypes.h`, `value.h`), demangling (`demangle.h`, `gdb-demangle.h`), and C++ ABI support interfaces (`cp-abi.h`, `cp-support.h`).
- Integration role: plugs into GDB’s C++ ABI abstraction so expression evaluation, RTTI-based dynamic typing, virtual call resolution, and base-class offset calculation work for binaries built with the older GNU ABI.
- Risks: many decisions are naming/layout heuristics tied to old g++ output; vtable interpretation is partly hard-coded; fallback handling for old compilers and multiple inheritance is explicitly imperfect; RTTI lookup depends on minimal symbols and demangling succeeding.
- Study notes: study `gnuv2_virtual_fn_field` alongside `TYPE_FN_FIELD_*`, `TYPE_VPTR_*`, and `get_vptr_fieldno`; then read `gnuv2_value_rtti_type` for how runtime type recovery piggybacks on vtable symbol names.
