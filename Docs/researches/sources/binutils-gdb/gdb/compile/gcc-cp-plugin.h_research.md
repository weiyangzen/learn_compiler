# Research: sources/binutils-gdb/gdb/compile/gcc-cp-plugin.h

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/gcc-cp-plugin.h`
- Purpose: small C++ wrapper around the raw GCC C++ front-end context/ops table, with a few debug-friendly overloads.
- Important symbols: `gcc_cp_plugin`, `set_callbacks`, `version`, generated declarations from `gcc-cp-fe.def`, plus extra overloads for `build_decl`, `start_class_type`, `finish_class_type`, and `pop_binding_level`.
- Integration role: typed façade used by `compile_cplus_instance` for libcc1 ABI access.
- Study notes: actual forwarding/debug-print logic is implemented in `compile-cplus-types.c`; callback registration includes enter/leave-user-expression hooks in addition to symbol/address oracles.
