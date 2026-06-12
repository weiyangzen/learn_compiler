# Research: sources/gcc/gcc/analyzer/sm-taint.cc

## Purpose
`sm-taint.cc` implements the analyzer’s taint-tracking checker for attacker-controlled data. It models taint sources, partial sanitization through control-flow bounds checks, and multiple sink categories such as array indexing, offsets, sizes, allocation sizes, access-attribute sizes, divisors, and assertion-driven control flow.

## Important APIs/Data Structures
- `taint_state_machine` defines states `tainted`, `has_lb`, `has_ub`, `stop`, and global `tainted-control-flow`.
- `bounds` records whether a tainted value lacks both bounds, only an upper bound, or only a lower bound.
- `alt_get_inherited_state` propagates taint through unary and binary `svalue` expressions, including arithmetic/comparison expressions and a special `TRUNC_MOD_EXPR` rule.
- `get_taint` converts checker state plus type signedness into externally meaningful bound information.
- `combine_states` merges taint states for composite expressions.
- The file also defines region-model helpers such as `check_region_for_taint`, `check_dynamic_size_for_taint`, and `mark_as_tainted`, expanding taint checking beyond the local checker callback interface.

## Control Flow
- `on_stmt` is the main source/sink dispatcher:
  - `fread` marks its destination buffer, and an underlying object if passed by address, as `tainted`;
  - calls to unknown-side-effect functions with `access` attributes are checked for tainted size arguments;
  - calls to assertion-failure handlers after tainted control flow emit `tainted_assertion`;
  - division/modulo assignments check for tainted divisors;
  - `gcond` and `gswitch` reset global control-flow taint and then re-mark it if their controlling expressions are tainted.
- `on_condition` performs sanitization modeling. Comparisons can upgrade `tainted` into `has_lb` or `has_ub`, or transition partially sanitized states to `stop` once both bounds are effectively established. A special case detects optimized unsigned range checks folded into subtraction-plus-compare form.
- `on_bounded_ranges` handles switch-case ranges by adding lower/upper bound knowledge and moving to `stop` when the combined ranges fully constrain the tainted value.
- `can_purge_p` keeps `has_lb` and `has_ub` from being purged so later bound-completion logic remains possible.
- `check_region_for_taint` walks parent regions looking for tainted array indices, byte offsets, and sized regions, then emits sink-specific diagnostics if out-of-bounds or arbitrary access remains plausible.
- `check_dynamic_size_for_taint` warns on tainted allocation sizes.

## Dependencies
- Uses broad analyzer infrastructure: `supergraph.h`, `region-model.h`, `constraint-manager.h`, `program-state.h`, and `pending-diagnostic.h`.
- Depends on GCC attribute parsing for `access` metadata and on tree-folding/range helpers for sanitization reasoning.
- Uses SARIF hooks to attach taint-specific metadata to results.

## Integration Points
- Registered through `make_taint_state_machine(logger *)` and loaded by `sm.cc`.
- Region-model methods in this file let memory accesses and dynamic allocations query taint state even when not driven directly by `on_stmt`.
- The checker depends on `sm_context::unknown_side_effects_p`, global state, bounded-range callbacks, and diagnostic-tree extraction, making it one of the heavier users of the generic `sm.h` framework.

## Risks
- Taint precision is sensitive to `svalue` canonicalization and to whether range checks survive optimization in recognizable forms.
- Clearing all taint on comparisons against `SK_UNKNOWN` prevents cascaded false positives but can hide real issues after complexity limits are hit.
- Source modeling is still selective in the inspected code; broader untrusted-input coverage depends on additional hooks elsewhere.
- Partial bound states are intentionally retained, which helps later reasoning but can grow path state if many values remain half-sanitized.

## Test/Build Signals
- Compiled only under `ENABLE_ANALYZER`.
- The file contains explicit comments about optimizer-transformed range checks, indicating it is expected to remain aligned with GIMPLE canonicalization behavior.
- SARIF property emission and region-model helper exports are signs this checker feeds multiple downstream reporting and analysis paths.
