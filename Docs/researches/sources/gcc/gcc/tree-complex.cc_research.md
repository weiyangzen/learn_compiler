# Research: sources/gcc/gcc/tree-complex.cc

## Purpose
`tree-complex.cc` lowers complex-number GIMPLE operations into scalar real/imaginary operations. It uses a small SSA propagation pass to determine whether values are purely real or purely imaginary, then rewrites assignments, arithmetic, comparisons, PHIs, and selected builtins/asm outputs into lower-level scalar form suitable for later optimization and RTL expansion.

## Important APIs/data structures
- Lattice model: `UNINITIALIZED`, `ONLY_REAL`, `ONLY_IMAG`, `VARYING`, stored in `complex_lattice_values`.
- Propagation engine: `class complex_propagate : public ssa_propagation_engine` with `visit_stmt` and `visit_phi`.
- Component maps:
  - `complex_variable_components`: maps `DECL_UID*2 + imag?` to backing real/imag vars.
  - `complex_ssa_name_components`: maps `SSA_NAME_VERSION*2 + imag?` to component SSA values.
  - `phis_to_revisit`: triplets of original complex PHIs and temporary real/imag PHIs that need late repair.
- Cleanup worklists: `need_eh_cleanup` and `dce_worklist`.
- Core helpers: `find_lattice_value`, `get_component_var`, `get_component_ssa_name`, `set_component_ssa_name`, `extract_component`, `update_complex_assignment`, `update_parameter_components`, `update_phi_components`.
- Expansion routines: `expand_complex_move`, `expand_complex_addition`, `expand_complex_multiplication`, `expand_complex_division`, `expand_complex_negation`, `expand_complex_paren`, `expand_complex_conjugate`, `expand_complex_comparison`, `expand_complex_asm`, `gimple_expand_builtin_cabs`, `expand_complex_operations_1`.
- Pass drivers: `tree_lower_complex`, `pass_lower_complex`, `pass_lower_complex_O0`.

## Control flow
The pass starts in `tree_lower_complex`:
1. `init_dont_simulate_again` scans the CFG, marks only relevant PHIs/statements for SSA propagation, and quickly exits if the function has no complex work worth lowering.
2. Allocate lattice storage, seed complex parameters as `VARYING`, and run `complex_propagate.ssa_propagate()`.
3. Allocate EH/DCE worklists, component maps, and component SSA vectors.
4. `update_parameter_components` creates real/imag default definitions on the entry edge for complex parameters.
5. Visit blocks in preorder/reverse-postorder order. For each block:
   - `update_phi_components` creates scalar PHIs for complex PHIs.
   - Each statement is processed by `expand_complex_operations_1`.
6. Revisit deferred PHIs whose initial scalar args had to be placeholders.
7. Commit queued edge insertions, run DCE from the worklist if optimizing, purge dead EH edges, and release all temporary structures.

Propagation stage:
- `visit_stmt` and `visit_phi` compute whether each complex SSA name can only have real or imaginary content. Addition uses bitwise OR as the meet/combine operation; multiplication/division infer result kind from operand kinds when both sides are not `VARYING`.

Rewrite stage:
- `extract_component` is the normalization hub. It extracts real/imag pieces from constants, memory refs, SSA names, bit-field refs, view-converts, and emits temporary loads when necessary to stay in valid GIMPLE.
- `expand_complex_move` handles assignments/returns/calls involving complex values and updates component SSA state.
- Arithmetic expansion uses specialized routines:
  - addition/subtraction exploit lattice information to skip zero components;
  - multiplication can emit direct scalar formulas, libcalls, or NaN-aware guarded libcall fallback blocks depending on `flag_complex_method`, optimization level, EH behavior, and NaN/signaling rules;
  - division picks straight, wide-range, or libcall algorithms depending on the same policy;
  - comparison lowers `EQ`/`NE` into per-component compares combined with `BIT_AND_EXPR`/`BIT_IOR_EXPR`.
- `gimple_expand_builtin_cabs` rewrites `cabs` into `abs`, `fabs(x)*sqrt(2)`, or `sqrt(a*a+b*b)` when target/math settings permit.
- EH-sensitive replacements call `maybe_clean_or_replace_eh_stmt` / `maybe_clean_eh_stmt` and mark affected blocks for later EH-edge cleanup.

## Dependencies
- Depends on CFG, SSA, and GIMPLE infrastructure: `tree-cfg.h`, `tree-dfa.h`, `tree-ssa.h`, `tree-ssa-propagate.h`, `gimple-iterator.h`, `cfghooks.h`, `cfganal.h`.
- Uses folding/layout/target facilities: `fold-const.h`, `stor-layout.h`, `gimple-fold.h`, `builtins.h`, `optabs-tree.h`, `target.h`.
- Integrates with EH and DCE subsystems via `tree-eh.h` and `tree-ssa-dce.h`.

## Integration points
- Produces `PROP_gimple_lcx` and runs as both a normal optimization pass (`cplxlower`) and a safety-net O0 pass (`cplxlower0`) when errors prevented the normal pipeline from running.
- Uses `insert_cond_bb`, edge insertion queues, scalar SSA names, PHIs, and cleanup APIs from CFG infrastructure.
- Hands off EH cleanup through `gimple_purge_all_dead_eh_edges` and may request `TODO_cleanup_cfg`.
- Builtin complex multiply/divide libcalls are selected via `BUILT_IN_COMPLEX_MUL_*` and `BUILT_IN_COMPLEX_DIV_*`.

## Risks
- The lattice is intentionally coarse. Incorrectly treating `UNINITIALIZED` or abnormal-PHI values as precise would create unsound scalarizations.
- GIMPLE validity constraints are strict, especially around `VIEW_CONVERT_EXPR`, memory references, and PHI arguments. `extract_component` contains several targeted workarounds; changing them carelessly can create invalid SSA/GIMPLE.
- Multiplication/division expansion is numerically delicate. The file explicitly distinguishes size/speed, EH, NaN, signaling-NaN, and overflow-risk cases.
- EH behavior is easy to regress because component statements may need to be inserted on specific edges or after split blocks, not simply adjacent to the original statement.

## Test/build signals
- Build signals include successful registration of both `cplxlower` and `cplxlower0` passes and correct linkage against SSA propagation, CFG insertion, and builtin selection code.
- Runtime validation signals include successful `TODO_update_ssa`, optional dead-EH purge, and DCE cleanup from `dce_worklist`.
- The O0 gate is itself a safety signal: if `PROP_gimple_lcx` is absent, the fallback pass ensures RTL expansion does not abort on remaining complex operations.
