# Research: sources/gcc/gcc/hooks.cc

## Purpose
Implements GCC's stock default hook functions. These are generic no-op, constant-return, null-return, identity, and unreachable implementations used to initialize target, language, and host hook tables when a port does not need specialized behavior.

## Important APIs/data structures
- Dozens of exported defaults matching declarations in `hooks.h`, including:
  - Boolean defaults such as `hook_bool_void_false`, `hook_bool_mode_true`, `hook_bool_tree_tree_false`.
  - Void no-ops such as `hook_void_void`, `hook_void_tree`, `hook_void_gcc_optionsp`.
  - Integer/`HOST_WIDE_INT` defaults such as `hook_int_rtx_0`, `hook_hwi_void_0`, `hook_uint_mode_0`.
  - Pointer/null defaults such as `hook_tree_void_null`, `hook_rtx_rtx_null`, `hook_constcharptr_void_null`.
  - Specialized helpers like `default_can_output_mi_thunk_no_vcall`, `hook_optmode_mode_uhwi_none`, and explicit trap defaults `hook_int_rtx_insn_unreachable`, `hook_stringslice_consttree_stringslice_consttree_unreachable`.

## Control flow
Each function is a tiny leaf routine returning a fixed value, doing nothing, returning its input, or calling `gcc_unreachable()`. The file's value is not algorithmic complexity but providing a complete library of signatures that other hook tables can reference safely.

## Dependencies
- Includes `config.h`, `system.h`, `coretypes.h`, `tm.h`, and `hooks.h`.
- Uses GCC types spanning RTL, trees, options, modes, DWARF CFI, and string slices.

## Integration points
- Consumed by target hooks, language hooks, and host hook initializer macros across GCC.
- `hosthooks-def.h` directly uses `hook_void_void`.
- Ports can mix these defaults with custom hook overrides to fill large vtable-like structures succinctly.

## Risks
- Defaults that silently return `false`, `0`, or `NULL` are safe only if the surrounding subsystem treats them as meaningfully unsupported; using the wrong default can mask missing port functionality.
- The explicit `gcc_unreachable()` variants are intentionally fatal if called; they should only initialize hooks that must always be overridden or must never be reached in a configuration.
- Signature sprawl means declaration/definition drift is a maintenance risk.

## Test/build signals
- No dedicated selftests.
- The main build signal is broad link-time coverage: many GCC hook tables reference these symbols, so missing or mismatched implementations would fail quickly.
