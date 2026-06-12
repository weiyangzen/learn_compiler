# Research: sources/gcc/gcc/tree-affine.cc

## Purpose
`tree-affine.cc` implements a compact affine-expression algebra over GCC trees. It converts tree expressions into bounded affine combinations, manipulates them arithmetically, expands SSA-defined names recursively when possible, rebuilds trees from affine forms, and answers limited structural questions such as constant-multiple and non-overlap checks. The file is a utility layer used by multiple optimization passes rather than a standalone pass.

## Important APIs/data structures
- `aff_tree` from the header is the core structure: result `type`, polynomial `offset`, up to `MAX_AFF_ELTS` `(tree, coefficient)` pairs, and optional `rest`.
- Initialization/building helpers:
  - `aff_combination_const`
  - `aff_combination_elt`
  - internal `aff_combination_zero`
- Algebra helpers:
  - `aff_combination_scale`
  - `aff_combination_add`
  - `aff_combination_add_elt`
  - `aff_combination_remove_elt`
  - `aff_combination_mult`
  - `aff_combination_convert`
- Conversion helpers:
  - `tree_to_aff_combination`
  - `tree_to_aff_combination_expand`
  - `aff_combination_to_tree`
  - internal `expr_to_aff_combination`
- Expansion/cache helpers:
  - `class name_expansion`
  - `aff_combination_expand`
  - `free_affine_expand_cache`
- Analysis helpers:
  - `aff_combination_constant_multiple_p`
  - `get_inner_reference_aff`
  - `aff_comb_cannot_overlap_p`
- Debugging:
  - `debug_aff`
  - internal `print_aff`

## Control flow
Expression decomposition:
- `tree_to_aff_combination` strips nops and dispatches on tree code.
- It recognizes pointer-plus, plus, minus, multiply-by-constant, negate, bit-not, selected conversions, address expressions, inner references, and constant/poly-int forms.
- Unsupported cases degrade safely to a single affine element containing the original expression.

Affine arithmetic:
- `aff_combination_add_elt` either merges with an existing equal operand, inserts a new element if there is capacity, or spills excess structure into `rest`.
- `aff_combination_scale` scales all coefficients and the offset, deleting elements that overflow to zero and folding `rest` appropriately.
- `aff_combination_mult` multiplies two affine combinations by distributing `c1` across the terms of `c2`, using tree multiplication when polynomial offsets prevent pure constant scaling.
- `aff_combination_convert` either rebuilds and reconverts for widening cases or truncates/rewrites elements for narrowing/same-width conversions.

Reconstruction:
- `aff_combination_to_tree` rebuilds a folded expression, handling pointer bases specially so pointer expressions become `fold_build_pointer_plus` rather than raw integer arithmetic.
- Negative offsets are emitted as subtraction-like forms to avoid ugly unsigned `+ 0xff..ff` trees.

SSA expansion:
- `aff_combination_expand` walks each element, looks through some widening conversions, follows SSA defining assignments, and recursively expands only expression forms that `tree_to_aff_combination` can understand.
- A `hash_map<tree, name_expansion *>` cache avoids exponential blow-up and uses an `in_progress` bit to catch impossible cycles through non-PHI SSA definitions.
- `tree_to_aff_combination_expand` is the public compose-and-expand entry point.

Queries:
- `aff_combination_constant_multiple_p` checks whether two affine combinations differ only by a single scalar multiple, requiring identical element sets and no `rest`.
- `get_inner_reference_aff` converts an object reference into `&base + offset` form and returns the base object plus accessed size.
- `aff_comb_cannot_overlap_p` only succeeds when the relative offset is a known constant and proves one region starts entirely before or after the other.

## Dependencies
- Core tree/GIMPLE folding infrastructure: `tree.h`, `gimple.h`, `fold-const.h`, `gimplify.h`.
- SSA/range query support: `ssa.h`, `value-query.h`; widening-conversion handling uses `get_range_query (cfun)` for some overflow-safe transform decisions.
- CFG expansion/pretty-print helpers: `cfgexpand.h`, `tree-pretty-print.h`, `dumpfile.h`.
- Public structure declarations live in `tree-affine.h`.

## Integration points
- Consumers can use the file as a general affine-normalization utility for induction-variable work, address analysis, and overlap reasoning.
- `tree_to_aff_combination_expand` integrates with SSA-based optimizers that want symbolic expansion without duplicating trees naively.
- `get_inner_reference_aff` bridges generic object-reference decomposition with clients that reason about base-plus-offset memory locations.
- Range-query use means the utility can fold some unsigned wrapping conversions more aggressively when current function range information is available.

## Risks
- The representation is intentionally bounded (`MAX_AFF_ELTS == 8`), so complex expressions degrade into `rest`, reducing analysis precision.
- Expansion deliberately avoids references and PHI-based cycles; users expecting full symbolic propagation may get conservative single-element results.
- Conversion handling relies on overflow semantics, precision comparisons, and current range data; wrong assumptions here can mis-normalize expressions.
- `aff_combination_constant_multiple_p` refuses `rest` forms and reordered-mismatch element sets, so callers must tolerate false negatives.
- Overlap proving only works for constant differences; it is safe but limited.

## Test/build signals
- Heavy use of `gcc_assert` guards internal invariants such as pointer-base placement, equal precisions for multiplication, and cache-cycle assumptions.
- `debug_aff` and dump helpers provide targeted observability during optimization debugging.
- The file has no pass registration of its own; build/test signal comes from successful linkage into passes that consume these helpers and from assertions triggered under checking builds.
