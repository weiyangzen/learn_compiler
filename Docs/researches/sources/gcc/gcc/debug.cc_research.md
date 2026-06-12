# Research: sources/gcc/gcc/debug.cc

## Purpose
`debug.cc` provides GCC's do-nothing debug hooks. It defines a complete `gcc_debug_hooks` vtable whose callbacks intentionally discard all debug events, plus trivial helper functions that satisfy each hook signature.

## Important APIs/data structures
- `do_nothing_debug_hooks`: canonical no-op instance of `gcc_debug_hooks`.
- Helper callbacks such as `debug_nothing_void`, `debug_nothing_tree`, `debug_nothing_int_charstar`, `debug_false_tree_charstarstar_uhwistar`, and `debug_true_const_tree`.

## Control flow
There is almost no runtime branching. Consumers select `do_nothing_debug_hooks` as the active debug backend, then every debug event routed through `debug_hooks` becomes a cheap no-op callback. The single non-void behaviors are:
- `debug_true_const_tree`, which returns `true` for `ignore_block`.
- `debug_false_tree_charstarstar_uhwistar`, which returns `false` for `die_ref_for_decl`.

The `do_nothing_debug_hooks` object wires every hook slot defined in `debug.h` to one of these helpers and sets `tree_type_symtab_field` to `TYPE_SYMTAB_IS_ADDRESS`.

## Dependencies
- Includes `tree.h` and `debug.h`.
- Uses GCC's attribute system for unused-parameter suppression.

## Integration points
- Acts as the fallback debug backend when no real debug format is active.
- Provides baseline hook implementations that other debug backends conceptually mirror or selectively override.
- Any code that blindly dereferences `debug_hooks` can rely on these functions existing and being safe.

## Risks
- Minimal direct risk; the primary hazard is semantic drift if `gcc_debug_hooks` gains new fields and this initializer is not updated.
- Returning `true` for `ignore_block` and `false` for `die_ref_for_decl` is part of the expected null-backend contract; changing those defaults would affect debug generation behavior.

## Test/build signals
- The file is simple enough that compilation is its main validation.
- Interface drift is caught by initializer/type mismatches when `debug.h` changes.
