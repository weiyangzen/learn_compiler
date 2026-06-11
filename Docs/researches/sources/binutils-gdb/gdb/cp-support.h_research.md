# Research: sources/binutils-gdb/gdb/cp-support.h

Source group: `group-000293-5109097726ec`
Grouped report: `Docs/researches/groups/group-000293-5109097726ec_research.md`

## `sources/binutils-gdb/gdb/cp-support.h`
Purpose: public declarations for GDB’s shared C++ support helpers.

Important symbols/configuration:
- Constants for anonymous namespace and operator parsing: `CP_ANONYMOUS_NAMESPACE_STR`, `CP_OPERATOR_STR`, and length macros.
- `demangle_parse_info` bundles parse tree, obstack lifetime, parser-added-parens state, and linked subsidiary parse infos.
- Declares canonicalization, demangling, name decomposition, overload lookup, RTTI lookup, search-name hashing, and symbol-matcher selection APIs.
- Declares namespace lookup interfaces implemented in `cp-namespace.c`.
- Declares parser/printer bridge functions `cp_demangled_name_to_comp`, `cp_comp_to_string`, and `cp_merge_demangle_parse_infos`.
- Exposes `maint_cplus_cmd_list` for maintenance subcommand registration.

Dependencies:
- Includes `symtab.h`, obstack support, array-view, and `<vector>`; forward-declares most heavy types.

Integration role:
- Shared header consumed by C++ support, namespace lookup, value printing, and language-specific lookup infrastructure.

Risks:
- This header exposes many low-level helpers; there is little abstraction boundary between parsing, lookup, and UI-facing matching code.
- `demangle_parse_info` stores raw tree pointers with obstack-owned backing storage, so lifetime rules matter.

Study notes:
- The comments are useful for semantic contracts, especially around `cp_remove_params_if_any`, hashing, and demangler wrappers always forcing `DMGL_VERBOSE`.
