# Research: sources/binutils-gdb/gdb/compile/compile-cplus-types.c

Source group: `group-000290-0007e1856059`
Grouped report: `Docs/researches/groups/group-000290-0007e1856059_research.md`

## `sources/binutils-gdb/gdb/compile/compile-cplus-types.c`
- Purpose: converts GDB C++ types into GCC C++ plug-in types, including namespaces, classes, methods, nested types, access control, and scope management.
- Important symbols: `compile_cplus_instance::convert_type` is the cached entrypoint; `type_name_to_scope`, `new_scope`, `enter_scope`, and `leave_scope` manage namespace/class context; `decl_name` canonicalizes names for the compiler plug-in.
- Configuration/debugging: default flags are `-std=gnu++11`; internal booleans `debug_compile_cplus_types` and `debug_compile_cplus_scopes` are exposed via `set/show debug` commands.
- Type coverage: references/pointers/arrays/typedefs/enums/structs/unions/functions/methods/member pointers/qualified types/complex/namespaces. Class conversion includes base classes, nested typedefs/types, methods, static fields, and field access flags.
- Integration role: the main C++ semantic bridge to libcc1; its scope stack is also used by C++ symbol conversion so class-local declarations land in the correct binding level.
- Risks/study notes: nested-type handling can redirect conversion to an enclosing type and then recover cached output; method support is partial for optimized-out or pure-virtual cases; array conversion still inherits C-style “zero lower bound only” restrictions; `gcc_cplus_enter_scope`/`leave_scope` callbacks are currently no-ops.
