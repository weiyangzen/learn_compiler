# Research: sources/binutils-gdb/libiberty/cp-demangle.h

Source group: `group-000522-643f70d825b0`
Grouped report: `Docs/researches/groups/group-000522-643f70d825b0_research.md`

## `sources/binutils-gdb/libiberty/cp-demangle.h`
- **Purpose:** internal header shared by `cp-demangle.c` and `cp-demint.c`; defines parser state, operator/builtin metadata, and low-level cursor macros.
- **Important symbols:** `struct demangle_operator_info`, `enum d_builtin_type_print`, `struct demangle_builtin_type_info`, `struct d_info`, cursor helpers `d_peek_char`, `d_peek_next_char`, `d_advance`, `d_check_char`, `d_next_char`, `d_str`, and internal linkage macro `CP_STATIC_IF_GLIBCPP_V3`.
- **Dependencies/configuration:** relies on `struct demangle_component` from `demangle.h`; `CHECK_DEMANGLER` swaps fast macros for checked inline helpers that abort on cursor misuse.
- **Integration role:** defines the ABI between the parser/printer core and the separate component-interface module. It also controls symbol visibility differences when embedding into `libstdc++`/`libgcc`.
- **Risks:** heavy macro use means parser correctness depends on callers obeying cursor preconditions documented in comments. This header is explicitly not for general inclusion; leaking it wider would couple outside code to fragile internals.
- **Study notes:** `struct d_info` is the key object to memorize; nearly every parser routine mutates `n`, `next_comp`, `next_sub`, `last_name`, and `expansion`.
