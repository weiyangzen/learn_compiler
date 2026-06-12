# Research: sources/gcc/gcc/value-relation.cc

## Purpose
`value-relation.cc` implements GCC's relation-oracle subsystem for SSA names. It tracks equivalences, partial equivalences, relational facts such as `<`/`<=`/`!=`, dominance-scoped propagation, path-local overrides, and transitive relation discovery used by the ranger ecosystem.

## Important APIs/Data Structures
- Relation algebra tables and helpers:
  - `relation_negate`
  - `relation_swap`
  - `relation_intersect`
  - `relation_union`
  - `relation_transitive`
- `adjust_equivalence_range`: floating-point special-case to widen zero-equivalent ranges to both signed zeros.
- `relation_oracle`: base API for querying and recording SSA relations.
- `equiv_oracle`:
  - manages full equivalence classes and partial equivalences (`VREL_PE8`, `VREL_PE16`, etc.)
  - key methods: `record`, `equiv_set`, `query`, `partial_equiv`
- `dom_oracle`:
  - dominance-scoped relation storage plus transitive derivation
  - key methods: `record`, `query`, `register_transitives`, `find_relation_dom`
- `path_oracle`:
  - temporary path-local overlay with kill support and fallback to a root oracle
- `value_relation`: value object holding `(relation_kind, op1, op2)` plus `swap`, `intersect`, `union_`, `apply_transitive`, and `create_trio`
- Iterator/support types:
  - `equiv_chain`
  - `relation_chain`
  - `block_relation_iterator`
  - `equiv_relation_iterator`

## Control Flow
- The file begins by defining relation algebra as lookup tables over `relation_kind`; all higher-level composition depends on these precomputed rules.
- Query flow:
  - public `relation_oracle::query` first normalizes statement/edge context to a basic block
  - equivalence queries check exact or partial equivalence before broader relation search
  - dominance queries walk immediate dominators until they find a matching relation/equivalence set
- Recording flow in `dom_oracle`:
  - equality and partial-equivalence facts are delegated to `equiv_oracle`
  - non-equality relations are stored per basic block in linked chains with bitmap summaries
  - if the block is below `param_relation_block_limit`, new facts may trigger `register_transitives`
- `register_transitives` searches dominating blocks for relations touching either operand or their equivalence classes, rewrites operands through equivalence when needed, and materializes new transitive relations subject to a work budget.
- `path_oracle` overlays additional equivalences/relations for path-sensitive reasoning and can suppress root-oracle facts after a killing definition.
- Dump helpers traverse per-block or path-local chains to expose the current relation state.

## Dependencies
- Depends on GCC tree, SSA, dominance, bitmap, obstack, and pretty-printing infrastructure.
- Uses range-related declarations from `gimple-range.h`; relation results are consumed by query/ranger code even though this file is relation-specific.
- Integrates with CFG objects (`basic_block`, `edge`), SSA metadata, and GCC tuning parameters such as `param_relation_block_limit` and `param_transitive_relations_work_bound`.

## Integration Points
- `range_query` in [`value-query.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-query.h) exposes a `relation_oracle` reference; this file provides the implementation behind that API.
- Dominance-aware passes can record facts at statements or edges and later query them through the generic oracle interface.
- Equivalence handling is intentionally aware of floating signed-zero semantics through `adjust_equivalence_range`, connecting relation tracking back to the `frange` model in [`value-range.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/value-range.cc).
- Iterators support clients that need to enumerate equivalence partners or block-local relations instead of asking only point queries.

## Risks
- Correctness depends on CFG/dominator validity; if dominance info is stale, oracle answers become unsound.
- Equality handling around PHIs and same-block definitions is carefully restricted to avoid use-before-def style false facts, which is easy to regress.
- Transitive closure is intentionally bounded by work budgets and block limits, so precision depends on tuning parameters.
- The subsystem uses bitmap summaries plus linked chains for speed; bugs in summary maintenance can silently hide or invent facts.
- Partial equivalence tracks bit-slice relationships by shared membership sets, which is compact but subtle and tightly coupled to SSA-use liveness checks.

## Test/Build Signals
- Local selftest coverage is narrow but real: `relation_tests()` verifies table assumptions such as commutativity of relation intersection and union.
- The file contains extensive dump/debug support, which is important because most validation for this subsystem happens during larger ranger/VRP testing rather than unit tests in this file.
- Many `gcc_checking_assert` guards defend SSA shape, PHI restrictions, relation normalization, and iterator expectations during checking builds.
