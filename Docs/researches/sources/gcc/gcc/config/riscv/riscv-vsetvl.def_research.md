# Research: sources/gcc/gcc/config/riscv/riscv-vsetvl.def

## Purpose

This file is a declarative rule table for the RISC-V `vsetvl` optimizer. It does not implement a pass by itself; instead, it centralizes the compatibility, availability, and merge rules used when two vector-state demands are compared or fused. The surrounding C++ code in `riscv-vsetvl.cc` includes this file multiple times with different macro definitions to generate the decision logic for SEW/LMUL, tail/mask policy, and AVL handling.

## Important APIs/Data Structures

- X-macro entry points
  - `DEF_SEW_LMUL_RULE(prev_demand, next_demand, fused_demand, compatible_p, available_p, fuse)`
  - `DEF_POLICY_RULE(prev_demand, next_demand, fused_demand, compatible_p, available_p, fuse)`
  - `DEF_AVL_RULE(prev_demand, next_demand, fused_demand, compatible_p, available_p, fuse)`
- Demand categories encoded by the including file
  - SEW/LMUL dimension: `sew_lmul`, `ratio_only`, `sew_only`, `ge_sew`, `ratio_and_ge_sew`
  - policy dimension: `tail_mask_policy`, `tail_policy_only`, `mask_policy_only`, `ignore_policy`
  - AVL dimension: `avl`, `non_zero_avl`, `ignore_avl`
- Referenced predicate and merge function names
  The file assumes the includer provides helpers such as `sew_lmul_eq_p`, `ratio_eq_p`, `max_sew_overlap_p`, `tail_policy_eq_p`, `avl_equal_p`, `can_use_next_avl_p`, `use_next_sew_lmul`, `modify_lmul_with_next_ratio`, `use_tail_policy`, `use_next_avl`, and `nop`.

## Control Flow

The file itself has no runtime control flow. Its operational flow is defined by how `riscv-vsetvl.cc` includes it:

1. The includer defines one of the `DEF_*_RULE` macros to emit a specific action.
2. `riscv-vsetvl.def` expands into a list of rule invocations.
3. The includer undefines the macro and may include the file again for a different action.

In practice, `riscv-vsetvl.cc` includes this file repeatedly to build:

- compatibility predicates:
  return whether a `prev` demand can be legally fused with a `next` demand
- availability predicates:
  return whether `prev` already satisfies `next` without inserting another `vsetvl`
- merge operations:
  rewrite the `prev` `vsetvl_info` so it becomes the fused state and update its demand class to `fused_demand`

The concrete rule sets are:

- SEW/LMUL rules
  These cover all pairings of SEW- and LMUL-related demand classes. They distinguish exact match, ratio-only match, exact SEW match, bounded `max_sew` overlap, and conversions where LMUL is recomputed from a carried ratio.
- policy rules
  These model tail and mask policy compatibility. `ignore_policy` is permissive and exact policy classes can be merged by copying the stricter tail/mask requirement from `next`.
- AVL rules
  These describe when AVL values are equal, when a non-zero AVL can substitute for a concrete AVL demand, and when a future AVL can be reused or copied backward.

## Dependencies

- Direct dependency on the includer's macro definitions. The file supplies empty macro defaults only so it can be parsed independently.
- Semantic dependency on the helper predicate and modifier functions implemented in `demand_system` within `riscv-vsetvl.cc`.
- Semantic dependency on the demand enum names declared in `riscv-vsetvl.cc`; the tokens in this file must stay aligned with those enums.

There are no standalone includes in this file, and it does not compile into useful behavior without an includer that provides the macros and helper identifiers.

## Integration Points

- Included by `riscv-vsetvl.cc` in:
  - `sew_lmul_compatible_p`
  - `sew_lmul_available_p`
  - `merge_sew_lmul`
  - `policy_compatible_p`
  - `policy_available_p`
  - `merge_policy`
  - `avl_compatible_p`
  - `avl_available_p`
  - `merge_avl`
- Acts as the single source of truth for the pass's pairwise fusion lattice. Changing a rule here changes both legality and profitability behavior wherever those inclusion sites are used.
- Because it is an X-macro table, the file effectively defines part of the generated control flow of `demand_system` without containing explicit C++ functions itself.

## Risks

- This file is highly brittle with respect to naming drift. If an enum value or helper function name changes in `riscv-vsetvl.cc`, the compile will fail or the table will no longer encode the intended semantics.
- Rule completeness matters. The including code expects exhaustive coverage and ends in `gcc_unreachable()` if no rule matches a given pair of demand classes.
- A single edit can affect three different behaviors at once: compatibility, availability, and merge. That is convenient but also risky because an apparently local rule change can alter redundancy elimination, hoisting legality, and emitted instruction shape simultaneously.
- The table encodes asymmetry in several cases, especially around `ratio_only`, `ge_sew`, and `non_zero_avl`. Reordering or “simplifying” rules without understanding directionality can break optimization correctness.

## Test/Build Signals

- The strongest build signal is compilation of `riscv-vsetvl.cc`: every inclusion site relies on these tokens expanding correctly into valid C++.
- Runtime/debug signal comes from the `vsetvl` pass dumps in `riscv-vsetvl.cc`. If a rule changes behavior, phase dumps will show different compatibility, availability, fusion, hoisting, deletion, or insertion decisions.
- Because the table feeds an exhaustive switch-by-macro pattern ending in `gcc_unreachable()`, missing or inconsistent rules are likely to surface quickly as backend ICEs or assertion failures rather than silent no-ops.
