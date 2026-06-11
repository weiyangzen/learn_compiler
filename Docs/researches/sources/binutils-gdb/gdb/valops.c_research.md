# Research: sources/binutils-gdb/gdb/valops.c

Source group: `group-000400-bf143c4d1076`
Grouped report: `Docs/researches/groups/group-000400-bf143c4d1076_research.md`

## `sources/binutils-gdb/gdb/valops.c`
- Purpose: implements GDB value operations beyond arithmetic: lookup of inferior functions, casts, dereference/address/reference formation, assignment, array/string construction, slicing, field/method/member resolution, C++ overload resolution, RTTI/dynamic_cast support, and target-memory coercion for values that originate in GDB storage.
- Important symbols:
  - `find_function_in_inferior`, `value_allocate_space_in_inferior`, `allocate_space_in_inferior`: bridge expression evaluation to inferior execution by locating/calling `malloc`.
  - `value_cast`, `value_cast_pointers`, `value_cast_structs`, `value_cast_to_fixed_point`, `value_reinterpret_cast`, `value_dynamic_cast`: central cast pipeline across scalar, pointer, struct inheritance, fixed-point, complex, and C++ runtime-checked casts.
  - `value_assign`: writes through `lval_memory`, `lval_register`, internal vars, and computed lvalues; handles bitfields, register conversion hooks, cache invalidation, and observer notifications.
  - `value_addr`, `value_ref`, `value_ind`, `value_coerce_array`, `value_coerce_function`, `value_coerce_to_target`: implement C/C++ lvalue/address semantics while preserving enclosing type and subobject offsets.
  - `search_struct_field`, `search_struct_method`, `value_struct_elt`, `value_struct_elt_for_reference`, `value_namespace_elt`: aggregate/member lookup across bases, anonymous fields, namespaces, and member pointers.
  - `find_overload_match`, `find_oload_champ*`, `typecmp`, `classify_oload_match`: overload resolution engine for source methods, free functions, and extension-language xmethods.
  - `value_rtti_indirect_type`, `value_full_object`, `value_of_this(_silent)`: RTTI and implicit-`this` support for C++ expression evaluation.
- Dependencies/configuration:
  - Heavy dependence on GDB core type/value APIs (`value.h`, `gdbtypes.h`), frame/register APIs, target memory transfer, symbol lookup, C++ ABI helpers (`cp-abi.h`, `cp-support.h`), xmethods/extensions, language hooks, and observer notifications.
  - Global `overload_resolution` is user-configurable via `set/show overload-resolution` in `INIT_GDB_FILE(valops)`.
- Integration role:
  - This is the evaluator-side counterpart to parsers and language frontends: once an expression resolves to values/types/symbols, `valops.c` performs the semantic actions and inferior interactions needed to realize it.
  - It also preserves debugger metadata important to later printing and dereference steps: enclosing type, embedded offsets, pointed-to offset, laziness, lvalue kind.
- Risks:
  - Many paths read inferior memory or invoke inferior code (`malloc`), so evaluation can have side effects and fail on inactive/broken targets.
  - C++ inheritance and RTTI logic is subtle; ambiguity handling, virtual base offsets, and clobbered vbase pointers are recurring failure points.
  - `value_assign` deliberately invalidates caches after memory/register writes; bugs here can desynchronize frame/reg state.
  - Some temporary type allocations are marked FIXME and imply lifetime-management debt for synthesized array/range types.
- Study notes:
  - Read `value_cast` and `value_assign` first; they are the main dispatchers.
  - For C++ lookup, follow `value_struct_elt` -> `search_struct_*` -> `find_overload_match`.
  - Track `embedded_offset`, `enclosing_type`, and `pointed_to_offset`; they explain how GDB models subobjects and adjusted pointers.
