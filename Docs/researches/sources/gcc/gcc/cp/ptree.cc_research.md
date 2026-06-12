# Research: sources/gcc/gcc/cp/ptree.cc

## Purpose

`ptree.cc` implements C++-specific tree pretty-printing and debugging helpers for GCC's C++ front end. The file extends generic tree dumping with knowledge of C++ declaration, type, identifier, lambda, overload, template, constraint, binding, and static-assert nodes so internal compiler state can be rendered in a readable form for diagnostics and developer debugging.

## Important APIs/Data Structures

- `cxx_print_decl(FILE *file, tree node, int indent)`: emits extra fields for C++ declarations, including function/template full names, module attachment/export state, pending inline info, and template metadata.
- `cxx_print_type(FILE *file, tree node, int indent)`: emits C++ type details such as template info, exception specifications, dependent type payloads, pack-expansion state, class special-member/operator flags, and base-count data for records.
- `cxx_print_identifier(FILE *file, tree node, int indent)`: prints identifier kind plus the current local binding pointer.
- `cxx_print_lambda_node(FILE *file, tree node, int indent)`: prints lambda default capture mode plus capture and `this` capture nodes.
- `cxx_print_xnode(FILE *file, tree node, int indent)`: dispatches on miscellaneous C++-specific tree codes such as `BASELINK`, `OVERLOAD`, `BINDING_VECTOR`, `TEMPLATE_INFO`, `CONSTRAINT_INFO`, `ARGUMENT_PACK_SELECT`, `DEFERRED_NOEXCEPT`, `TRAIT_EXPR`, `LAMBDA_EXPR`, `STATIC_ASSERT`, `PTRMEM_CST`, and `TU_LOCAL_ENTITY`.
- `debug_tree(cp_expr node)`: overload that unwraps `cp_expr` and forwards to the generic `debug_tree`.
- `debug_overload(tree node)`: iterates an overload set with `lkp_iterator` and prints pointer, hidden/using flags, source location, and rendered declaration name.

Key data structures are `tree` nodes and tree-code-specific payloads accessed through macros and helpers such as `TREE_CODE`, `DECL_TEMPLATE_INFO`, `TYPE_TEMPLATE_INFO`, `TYPE_BINFO`, `BINDING_VECTOR_CLUSTER`, `tree_constraint_info`, and `expanded_location`.

## Control Flow

- `cxx_print_decl` starts with early special cases:
  - `FIELD_DECL` only prints `mutable` and returns.
  - `FUNCTION_DECL` and `TEMPLATE_DECL` print richer name/template information.
- It then normalizes the node through `STRIP_TEMPLATE`, checks whether the underlying declaration category can carry module metadata, and conditionally prints importing-module, purview, attachment, and export flags.
- If the node is not a declaration with C++ language-specific payload, the function returns early. Otherwise it emits additional flags like `not-really-extern`, `pending-inline-info`, and `template-info`.
- `cxx_print_type` first prints `TYPE_TEMPLATE_INFO` if present, then uses a large `switch` to handle tree-code-specific type payloads. Many cases return immediately after printing their specialized fields.
- For record/union class-like types, the function continues past the `switch`, emits pointer-to-member-function type details when present, rejects non-class types, then prints a human-readable full name and a compact sequence of class capability flags before record-specific binfo/template/interface fields.
- `cxx_print_xnode` is the main miscellaneous dispatcher. Each case extracts and prints children or scalar metadata for the node kind, often using `print_node` recursively. The `BINDING_VECTOR` case is the most involved: it iterates clusters and slots, formats a synthetic prefix describing module span and cluster position, then prints either lazy slot info, a nested node, or `NULL`.
- `debug_overload` performs a linear walk over overload candidates and prints one line per declaration.

## Dependencies

Direct includes are:

- `config.h`
- `system.h`
- `coretypes.h`
- `cp-tree.h`
- `print-tree.h`

From local usage, the file depends heavily on:

- Generic tree-printing utilities: `print_node`, `indent_to`.
- C++ declaration/type stringification helpers: `decl_as_string`, `type_as_string`.
- Tree access macros and predicates from the C++ front end: `TREE_CODE`, `VAR_OR_FUNCTION_DECL_P`, `CLASS_TYPE_P`, `TYPE_PTRMEMFUNC_P`, `PRIMARY_TEMPLATE_P`, and many node-specific field macros.
- Module-related helpers: `get_importing_module`, `module_name`, and module flag predicates/macros.
- Source-location expansion: `expand_location`.
- Overload iteration support: `lkp_iterator`.

## Integration Points

- The `cxx_print_*` naming and signatures indicate this file plugs C++-specific behavior into GCC's generic tree-printing subsystem declared through `print-tree.h`.
- `debug_tree(cp_expr)` integrates the C++ wrapper expression type with the existing generic `debug_tree` entry point by unwrapping to `tree`.
- `debug_overload` serves as a developer-facing inspection helper for overloaded lookup results, likely used during interactive debugging or ad hoc instrumentation.
- The reportable fields chosen here mirror semantic data owned by the C++ front end: templates, modules, constraints, lambdas, overload resolution artifacts, and class special-member bookkeeping.

These integration points are inferred from this file's function names, signatures, and include set rather than from external source inspection.

## Risks

- The file is debug/inspection infrastructure, so drift is a maintenance risk: when C++ front-end node layouts or flags change, these printers can become stale and silently omit important state.
- Several paths emit raw pointers such as `DECL_PENDING_INLINE_INFO`, `IDENTIFIER_BINDING`, and declaration addresses in `debug_overload`; this is useful for debugging but not stable for machine parsing or deterministic output comparisons.
- `BINDING_VECTOR` printing manually formats cluster metadata with `sprintf` into a fixed `char pfx[32]`. The current strings are small, but this is a localized buffer-management risk if formatting requirements expand.
- Many branches are guarded by predicates like `DECL_LANG_SPECIFIC`, `CLASS_TYPE_P`, or null checks. Missing one of these in future edits could make the printers crash on partially formed compiler trees.
- `debug_overload` assumes `DECL_SOURCE_LOCATION` can be expanded meaningfully for every iterated declaration; malformed or synthetic declarations may degrade output quality.

## Test/Build Signals

- This file has no self-contained tests or assertions visible in the source; correctness is mainly signaled by successful compiler build and by usable debug output during front-end development.
- The presence of `DEBUG_FUNCTION` wrappers and stdout/stderr-oriented formatting indicates a debugging aid rather than a runtime feature with direct end-user tests.
- Because the code relies almost entirely on macros and helper APIs from the surrounding GCC C++ front end, build breakage is an important signal: API or node-layout changes in headers should surface quickly as compile errors here.
- Behavioral verification is likely manual or indirect: developers inspect printed trees/overload dumps while diagnosing parser, template, module, or semantic-analysis issues.
