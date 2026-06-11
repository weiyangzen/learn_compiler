# Research: sources/binutils-gdb/gdb/compile/compile-cplus.h

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-cplus.h`
- Purpose: public C++ compile-support declarations and scope model.
- Important symbols: `scope_component` stores one unqualified name plus `block_symbol`; `compile_scope` is a vector-like wrapper with private `m_nested_type` and `m_pushed` state; `compile_cplus_instance` owns the `gcc_cp_plugin` and a scope stack.
- Exposed APIs: `type_name_to_scope`, `gcc_cplus_convert_symbol`, `gcc_cplus_symbol_address`, `convert_type`, `new_scope`, `enter_scope`, `leave_scope`, `decl_name`, plus helpers for qualifiers/pointers/references.
- Configuration: wraps C++ plug-in enums with `DEF_ENUM_FLAGS_TYPE` for qualifiers, ref qualifiers, and symbol kinds.
- Integration role: header contract for all C++ compile pieces, especially scope-aware type/symbol conversion.
- Study notes: `compile_scope` intentionally exposes only selected `std::vector` operations; nested-type recovery via `nested_type()` is central to avoiding duplicate/incorrect class definitions.
