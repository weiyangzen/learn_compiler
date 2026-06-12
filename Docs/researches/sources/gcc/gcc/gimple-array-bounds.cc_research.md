# Research: sources/gcc/gcc/gimple-array-bounds.cc

## Purpose
This file implements GCC's GIMPLE-level array-bounds warning pass. It walks reachable statements in dominator order, queries range and pointer analyses, detects out-of-bounds `ARRAY_REF`, `MEM_REF`, and address computations, and emits diagnostics for `-Warray-bounds`, `-Wzero-length-bounds`, and `-Wstrict-flex-arrays`.

## Important APIs/Data Structures
- `array_bounds_checker`: pass-local analysis object holding `function *fun`, current `gimple *m_stmt`, and `pointer_query m_ptr_qry`.
- Range support: `get_range_query`, `irange`, `int_range_max`, `range_of_expr`, `get_legacy_range`.
- Pointer/object-size support: `pointer_query::get_ref`, `access_ref`, `compute_objsize`, `mem_ref_offset`.
- Tree helpers: `array_ref_*` accessors, `component_ref_sam_type`, `array_ref_flexible_size_p`, `build_printable_array_type`, `get_addr_base_and_unit_offset`.
- Pass plumbing: `check_array_bounds_dom_walker`, `pass_array_bounds`, `make_pass_array_bounds`.

## Control Flow
`pass_array_bounds::execute` computes dominators, enables ranger, constructs an `array_bounds_checker`, runs `check()`, then disables ranger. `check()` uses a `dom_walker` subclass to iterate reachable basic blocks and statements. Each statement is traversed with `walk_gimple_op`, which dispatches to `check_array_bounds`.

`check_array_bounds` classifies tree nodes:
- `ARRAY_REF` goes to `check_array_ref`.
- `MEM_REF` goes to `check_mem_ref`.
- `ADDR_EXPR` goes to `check_addr_expr` and stops subtree recursion.
- Certain base-class member accesses are filtered by `inbounds_memaccess_p` to avoid known false positives.

`check_array_ref` computes low/high subscript information, refines ranges through SSA/ranger, derives array upper bounds including flexible-array and trailing-array heuristics, then emits warnings and source notes when ranges do not intersect legal bounds.

`check_mem_ref` asks `pointer_query` for byte-offset and object-size ranges, diagnoses fully or partially out-of-bounds accesses, and optionally checks intermediate offsets at `-Warray-bounds=2`.

`check_addr_expr` handles the special one-past-the-end case for address-taking and recursively checks nested `ARRAY_REF`/`MEM_REF` chains.

## Dependencies
- Front-end/middle-end IR infrastructure: `tree.h`, `gimple.h`, `ssa.h`, `gimple-iterator.h`, `gimple-walk.h`, `tree-cfg.h`, `domwalk.h`.
- Analysis layers: `pointer-query.h`, `tree-vrp.h`, `vr-values.h`, `gimple-range.h`.
- Diagnostics: `diagnostic-core.h`, `diagnostic-context-rich-location.h`, `intl.h`.
- Pass framework: `tree-pass.h`.

## Integration Points
- Consumes the current function range query through ranger, so it depends on prior SSA/range infrastructure being valid.
- Suppresses warnings on enclosing refs/statements to avoid duplicate diagnostics and to coordinate with related string overflow/overread warnings.
- Emits `dump_file` detail traces when dump flags request them.
- Registered as the `"bounds"` GIMPLE pass via `make_pass_array_bounds`.

## Risks
- The logic contains deliberate heuristics for flexible arrays, trailing members, dynamic allocation, and inheritance; these reduce false positives but can miss real bugs or still misclassify edge cases.
- `inbounds_memaccess_p` is explicitly a hack around specific PRs, so behavior is intentionally conservative rather than principled.
- Diagnostic precision depends on ranger and pointer-query quality; stale or imprecise ranges directly affect false-positive/false-negative rates.
- The pass assumes reachable CFG and valid dominance information; malformed SSA/CFG state would undermine diagnostics.

## Test/Build Signals
- The gate requires `flag_tree_vrp` and either `warn_array_bounds` or `warn_strict_flex_arrays`.
- Pass prerequisites are `PROP_ssa`; successful execution also requires dominance calculation and ranger enablement.
- Good validation signals are warning-oriented tests covering constant indices, SSA ranges, MEM_REF byte offsets, flexible arrays, zero-length arrays, inheritance corner cases, and `-Warray-bounds=2` intermediate-offset reporting.
