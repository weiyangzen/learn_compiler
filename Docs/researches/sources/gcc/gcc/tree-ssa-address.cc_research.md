# Research: sources/gcc/gcc/tree-ssa-address.cc

## Purpose
`tree-ssa-address.cc` implements GCC utilities for lowering tree-level memory addresses into `MEM_REF` or `TARGET_MEM_REF` forms that match target addressing modes. It decomposes affine addresses, selects base/index/scale/offset layouts, validates them against target hooks, and preserves alias/points-to metadata when rebuilding references.

## Important APIs and data structures
- `struct mem_addr_template`
  - A cached RTL template plus patch points for step and offset fields, used to avoid repeatedly rebuilding the same fake address shape when validating addresses.
- `struct mem_address` is declared in the header and manipulated throughout this file as the decomposition container: `symbol`, `base`, `index`, `step`, `offset`.
- Address construction/validation APIs:
  - `addr_for_mem_ref (struct mem_address *, addr_space_t, bool)`
  - `addr_for_mem_ref (tree exp, addr_space_t, bool)`
  - `valid_mem_ref_p`
  - `create_mem_ref`
  - `create_mem_ref_raw`
- Decomposition/manipulation helpers:
  - `get_address_description`
  - `tree_mem_ref_addr`
  - `move_fixed_address_to_symbol`
  - `addr_to_parts`
  - `gimplify_mem_ref_parts`
  - `maybe_fold_tmr`
  - `copy_ref_info`
  - `preferred_mem_scale_factor`
- Heuristic helpers:
  - `multiplier_allowed_in_address_p`
  - `most_expensive_mult_to_index`
  - `mem_ref_valid_without_offset_p`
  - `add_offset_to_base`

## Control flow
There are two main workflows in the file.

1. Validation and RTL address modeling:
- `addr_for_mem_ref` converts a `mem_address` into an RTL address expression in the requested address space.
- When `really_expand` is false, it uses cached `mem_addr_template` instances with fake registers/symbols to test address shape cheaply.
- When `really_expand` is true, it expands tree operands to RTL, folds constant bases into offsets if needed, and produces a final address suitable for the backend.
- `valid_mem_ref_p` uses that RTL form with `memory_address_addr_space_p` to ask the target whether the address is legal.

2. Tree-level decomposition and reconstruction:
- `create_mem_ref` starts from an affine address (`aff_tree`) and desired memory type.
- `addr_to_parts` splits the affine expression into `symbol/base/index/step/offset`, preferring fixed symbols, hints, loop-variant indices, and expensive legal multipliers.
- `gimplify_mem_ref_parts` forces base/index expressions into acceptable GIMPLE operands before validation.
- `create_mem_ref_raw` tries to directly build either a plain `MEM_REF` or a `TARGET_MEM_REF`.
- If the target rejects the initial shape, `create_mem_ref` progressively simplifies the address:
  - merges symbol into base/index,
  - materializes scaled index multiplication,
  - folds offset into invariant base or index,
  - combines base and index,
  - finally folds offset into base.
- The function asserts that some simplest legal form must exist by the end.

Supporting flows:
- `get_address_description` extracts `mem_address` parts from an existing `TARGET_MEM_REF`.
- `maybe_fold_tmr` folds constant `base`, `symbol`, or `index*step` pieces into the offset and rebuilds a new reference without re-verifying legality.
- `copy_ref_info` transfers volatility, side effects, pointer points-to information, dependence clique metadata, and possibly stronger alignment from an old memory ref to a rebuilt one.
- `preferred_mem_scale_factor` compares address costs for unscaled vs scaled-index forms to guide higher-level users.

## Dependencies
- Depends on GCC tree and RTL infrastructure together: `tree`, `gimple`, affine address utilities (`aff_tree`, `aff_combination_remove_elt`), target hooks, RTL generation, `memory_address_addr_space_p`, and `address_cost`.
- Includes loop/IV analysis support via `tree-ssa-loop-ivopts.h`.
- Uses folding and gimplification helpers extensively to build legal intermediate expressions.
- Includes generated GC support at the end through `gt-tree-ssa-address.h`.

## Integration points
- This file is a shared utility layer for optimizers that synthesize or transform memory references, especially IV/addressing optimizations and any pass creating `TARGET_MEM_REF`.
- The output references are tailored to target legality, so the backend and expander rely on the chosen shapes being close to what the target can encode.
- `copy_ref_info` is an important bridge to alias analysis and dependence tracking because rebuilding a ref would otherwise drop useful metadata.
- `preferred_mem_scale_factor` exposes target-cost information to clients deciding whether to represent element access using scaled index addressing.

## Risks
- Correctness depends on subtle separation between pointer base and numeric offset. The file comments explicitly note that some symbol/thread-local cases are only approximately modeled.
- The staged simplification in `create_mem_ref` is heuristic. A future change that alters the ordering can change generated code quality or legality on specific targets.
- `maybe_fold_tmr` deliberately rebuilds a new ref without legality verification after propagation/folding; callers must ensure the transformation context tolerates that assumption.
- Metadata preservation is partial by design: `copy_ref_info` can transfer alias/points-to/dependence/alignment information, but not flow-sensitive misalignment info on SSA names.
- Cached multiplier legality in `multiplier_allowed_in_address_p` and address templates are target/mode/address-space sensitive; stale assumptions would affect many passes.

## Test/build signals
- The file uses many `gcc_assert` checks around decomposition invariants and fallback stages, providing strong checking-build signals.
- The dump machinery prints allowed multipliers and address parts, which helps investigate address-shape decisions under `TDF_DETAILS`.
- Successful compilation depends on the consistency of tree-level and RTL-level address semantics; failures commonly surface as target-specific legality assertions or invalid-address generation during backend expansion.
- The presence of explicit fallbacks in `create_mem_ref` is itself a quality signal: if the initial form fails often, target-specific performance may regress even when correctness remains intact.
