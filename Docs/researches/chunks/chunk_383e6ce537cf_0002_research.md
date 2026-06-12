# Chunk Research: chunk_383e6ce537cf_0002

Source path: `sources/gcc/gcc/ada/gcc-interface/utils.cc`
Line range: 7706-7838

## Scope

This chunk closes the Ada front end's `zero_call_used_regs` attribute handler, then defines the builtin function installation path used by `gnat_install_builtins`. It ends with generated GC/type include files for this translation unit.

## APIs And Entry Points

- `handle_zero_call_used_regs_attribute(tree *node, tree name, tree args, int flags, bool *no_add_attrs)` is entered before this chunk, but lines 7706-7737 contain its argument normalization and validation tail. It accepts an Ada `pragma Machine_Attribute` argument that may have been converted from a string into an `IDENTIFIER_NODE`, converts that case back to a `STRING_CST`, verifies the argument is a recognized `zero_call_used_regs` option, reports diagnostics on invalid input, and returns `NULL_TREE`.
- `def_builtin_1(enum built_in_function fncode, const char *name, enum built_in_class fnclass, tree fntype, tree libtype, bool both_p, bool fallback_p, bool nonansi_p, tree fnattrs, bool implicit_p)` is the local worker used by `DEF_BUILTIN` expansion. It conditionally creates one `__builtin_*` declaration and, when requested, the corresponding library-name declaration.
- `install_builtin_functions(void)` expands `ada-builtins.def` followed by GCC's common `builtins.def` through local `DEF_BUILTIN` and `DEF_ADA_BUILTIN` macros, routing each enabled builtin into `def_builtin_1`.
- `gnat_install_builtins(void)` is the exported Ada builtin installation entry point declared in `gigi.h` and called from `ada/gcc-interface/trans.cc`. It initializes builtin elementary types, function types, builtin attributes, common builtin nodes, target-specific builtins, and finally the common/Ada builtin declarations.

## Control Flow

The attribute handler tail first handles the Ada-specific representation mismatch caused by `pragma Machine_Attribute`: if the first argument is an identifier, it mutates `TREE_VALUE(args)` to a newly built string containing the identifier text. It then rejects non-string arguments via `error_at`, sets `*no_add_attrs = true`, and exits. For string arguments, it linearly scans the global `zero_call_used_regs_opts` table until the sentinel entry with `name == NULL`; a match leaves the attribute addable, while a miss emits an "unrecognized" diagnostic and suppresses adding the attribute.

`def_builtin_1` is deliberately defensive. It returns immediately when `builtin_decl_explicit(fncode)` is already installed, preserving earlier setup such as common internal builtins. It also skips declarations with `fntype == error_mark_node`, which can arise from unavailable builtin types initialized in the previous chunk. For declarations it does create, it asserts that any two-name or fallback builtin uses a `__builtin_` name, derives the library name by skipping the `__builtin_` prefix, calls `add_builtin_function`, optionally adds the unprefixed library variant for `both_p`, then registers the explicit builtin with `set_builtin_decl`.

`install_builtin_functions` is macro-driven. Each `DEF_BUILTIN` entry is guarded by `if (NAME && COND)`, maps type and attribute enum values through `builtin_types` and `built_in_attributes`, and invokes `def_builtin_1`. `DEF_ADA_BUILTIN` wraps Ada-only entries as `BUILT_IN_FRONTEND`, `__builtin_`-prefixed, non-fallback, implicit builtins. Inclusion order matters: `ada-builtins.def` is included before `builtins.def` so local Ada definitions can take precedence when `def_builtin_1` sees an already installed builtin code.

`gnat_install_builtins` imposes the required initialization order: types first, attributes next, then `build_common_builtin_nodes`, target-specific `targetm.init_builtins()`, and finally `install_builtin_functions`. This order gives generic middle-end builtins a chance to install specially configured declarations before the generic `builtins.def` pass would otherwise create them.

## State And Data Dependencies

- `TREE_VALUE(args)` may be modified in place when the `zero_call_used_regs` argument was represented as an `IDENTIFIER_NODE`.
- `*no_add_attrs` is the attribute-processing state bit used to suppress attribute attachment after diagnostics.
- `zero_call_used_regs_opts` comes from GCC option infrastructure (`opts.cc`/`opts.h`) and is the authoritative list of accepted spellings for the attribute argument.
- `builtin_types` and `built_in_attributes` are `GTY(())` arrays initialized earlier in `utils.cc` by `install_builtin_function_types` and `install_builtin_attributes`; this chunk assumes those arrays are valid before macro expansion consumes them.
- `flag_isoc94`, `flag_isoc99`, `flag_isoc11`, `flag_isoc23`, and `flag_isoc2y` are static compatibility variables set to zero for conditional expressions in common builtin definitions. They affect which `builtins.def` entries pass their `COND` guards.
- Global GCC builtin state is updated through `add_builtin_function`, `set_builtin_decl`, and target hook `targetm.init_builtins`.
- The final `#include "gt-ada-utils.h"` and `#include "gtype-ada.h"` connect this file's `GTY`-marked state to GCC's generated garbage collection/type metadata.

## External Dependencies

This chunk depends on GCC tree APIs and diagnostics (`TREE_CODE`, `TREE_VALUE`, `build_string`, `STRING_CST`, `TREE_STRING_POINTER`, `DECL_SOURCE_LOCATION`, `error_at`, `NULL_TREE`), builtin registration APIs (`builtin_decl_explicit`, `add_builtin_function`, `set_builtin_decl`, `build_common_builtin_nodes`), target hooks (`targetm.init_builtins`), and macro data files (`ada-builtins.def`, `builtins.def`). It also relies on builtin type and attribute enums/macros defined earlier through `builtin-types.def`, `ada-builtin-types.def`, and `builtin-attrs.def`.

## Risks And Edge Cases

- `def_builtin_1` computes `libname = name + strlen("__builtin_")` unconditionally after only asserting the prefix for `both_p` or `fallback_p`. Entries without the prefix are expected only when neither library variant nor fallback is needed; in those cases the derived pointer is not semantically used except passed as `NULL` fallback. A malformed `builtins.def` entry with `fallback_p` or `both_p` and no prefix would trip the assertion.
- The Ada frontend does not honor C command-line controls such as `-fno-builtin` for the unprefixed `both_p` variants; the comment flags this as intentional or at least known behavior.
- Builtins whose function type is `error_mark_node` are silently skipped. This avoids crashes but can leave a later intrinsic lookup without a builtin declaration if the earlier type layer could not model a required C type.
- `zero_call_used_regs` validation only checks the spelling against the common option table. Semantic compatibility with a target's actual register-clearing implementation is handled outside this chunk.
- The macro inclusion order is subtle. Any future reordering of `ada-builtins.def`, `builtins.def`, or `build_common_builtin_nodes` could change which declaration wins for shared `enum built_in_function` values.

## Unresolved Cross-Chunk References

- The beginning of `handle_zero_call_used_regs_attribute`, including its function-only check and initial `decl`/`id` setup, is in the immediately preceding lines before this chunk.
- `install_builtin_elementary_types`, `install_builtin_function_types`, `install_builtin_attributes`, `builtin_types`, and `built_in_attributes` are defined earlier in the builtin-support section of this same oversized file.
- `builtin_decl_for` and the `builtin_decls` tracking described earlier in the file explain how declarations installed here are later found for Ada intrinsic processing.
- The actual Ada builtin list is in `sources/gcc/gcc/ada/gcc-interface/ada-builtins.def`; the common builtin list and condition macros are in `sources/gcc/gcc/builtins.def` and related GCC definition files.
- `gnat_install_builtins` is invoked from `sources/gcc/gcc/ada/gcc-interface/trans.cc`, outside this chunk, during Ada translation initialization.
