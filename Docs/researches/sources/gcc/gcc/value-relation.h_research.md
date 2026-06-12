# Research: sources/gcc/gcc/value-relation.h

## Purpose

`value-relation.h` declares GCC's relational-analysis interface for SSA names. It defines the relation lattice (`relation_kind`), helper transforms for combining or inverting relations, compact relation encodings for range propagation, and several oracle classes that store and query equivalence and ordering facts at basic-block or edge granularity. The header is a contract layer for ranger and other range-query clients that need dominance-aware facts such as `x == y`, `x < y`, or partial bit-width equivalence.

## Important APIs and Data Structures

### `relation_kind`

The `relation_kind` enum is the core relation vocabulary. It covers:

- `VREL_VARYING`: no known relation.
- `VREL_UNDEFINED`: contradictory or impossible relation.
- Ordering/equality relations: `VREL_LT`, `VREL_LE`, `VREL_GT`, `VREL_GE`, `VREL_EQ`, `VREL_NE`.
- Partial equivalence relations: `VREL_PE8`, `VREL_PE16`, `VREL_PE32`, `VREL_PE64`.

Supporting free functions include `relation_union`, `relation_intersect`, `relation_negate`, `relation_swap`, `print_relation`, `adjust_equivalence_range`, `pe_to_bits`, `bits_to_pe`, and `pe_min`. Inline predicates classify ordering and equivalence forms.

### `relation_oracle`

`relation_oracle` is the abstract querying/recording surface. It provides:

- `record(gimple *, relation_kind, tree, tree)` and `record(edge, ...)` wrappers.
- Virtual `record(basic_block, relation_kind, tree, tree)` for storage backends.
- `query(gimple *, tree, tree)` and `query(edge, ...)` wrappers.
- Virtual `query(basic_block, tree, tree)` and `query(basic_block, const_bitmap, const_bitmap)`.
- Equivalence helpers through virtual `equiv_set(tree, basic_block)` and `partial_equiv_set(tree)`.
- Debug and dump hooks.

The base class also stores `m_lhs_equiv_set_p`, a bitmap used to suppress duplicate equivalence registrations from the same statement.

### Equivalence storage types

- `equiv_chain`: holds one equivalence set as a bitmap of SSA names plus its owning basic block and a linked-list pointer.
- `pe_slice`: represents partial equivalence metadata for one SSA base, including the relation width code and member bitmap.

### `equiv_oracle`

`equiv_oracle` specializes `relation_oracle` for equality-style reasoning. Its main state is:

- `m_equiv_set`: bitmap indicating SSA names that participate in equivalence classes.
- `m_equiv`: vector indexed by basic block, each entry a linked list of `equiv_chain`.
- `m_self_equiv`: per-SSA self-equivalence bitmaps.
- `m_partial`: vector of `pe_slice` partial-equivalence records.
- `bitmap_obstack` and `obstack` allocators for bitmap/chain lifetime management.

Key APIs:

- `equiv_set(tree, basic_block)`
- `record(basic_block, relation_kind, tree, tree)`
- `partial_equiv(tree, tree, tree *base = NULL) const`
- `query(...)` overloads for SSA pairs and equivalence-bitmaps

Private helpers such as `find_equiv_block`, `find_equiv_dom`, `register_equiv`, and `add_equiv_to_block` show that equivalence facts are organized per block and searched up dominance ancestry.

### Relation storage types

- `relation_chain_head`: per-block summary containing a bitmap of participating SSA names, a linked-list head, and a relation count. It can search for a relation between two equivalence sets.
- `value_relation`: concrete representation of one relation between two SSA names, with mutation (`set_relation`, `swap`), lattice operations (`union_`, `intersect`), transitive composition (`apply_transitive`), trio generation, and dumping.
- `relation_trio`: packs three pairwise relations among `lhs`, `op1`, and `op2` into one integer for range-ops consumers.

### `dom_oracle`

`dom_oracle` extends `equiv_oracle` with non-equality relations tracked over dominance. Important members:

- `m_do_trans_p`: whether transitive registration is enabled.
- `m_tmp`, `m_tmp2`: scratch bitmaps.
- `m_relation_set`: bitmap marking SSA names participating in block relations.
- `m_relations`: vector indexed by basic block, each entry a `relation_chain_head`.

Key APIs:

- `record(basic_block, relation_kind, tree, tree)`
- `query(basic_block, tree, tree)`
- `query(basic_block, const_bitmap, const_bitmap)`
- `next_relation(...)` for block iteration
- `set_one_relation` and `register_transitives` for relation insertion and closure maintenance

### `path_oracle`

`path_oracle` is a lightweight overlay oracle for path-sensitive reasoning. It keeps local equivalences and relations in a single list, resolves misses against an optional root oracle, supports `killing_def(tree)` to invalidate path-local facts, and can be reset with `reset_path`.

### Iteration APIs

- `equiv_relation_iterator` plus `FOR_EACH_EQUIVALENCE`, `FOR_EACH_PARTIAL_EQUIV`, and `FOR_EACH_PARTIAL_AND_FULL_EQUIV`
- `block_relation_iterator` plus `FOR_EACH_RELATION_BB` and `FOR_EACH_RELATION_NAME`

These macros expose the stored relational facts to clients without exposing concrete internal containers.

## Control Flow

The declared control flow is centered on record/query operations:

1. A client derives a relation from a `gimple`, `edge`, or known `basic_block` context and calls `record`.
2. Wrapper overloads normalize statement- and edge-based facts into block-based storage. Comments indicate edge facts are only materialized on destination blocks when the destination is a single-predecessor/single-successor compatible case, depending on the oracle.
3. `equiv_oracle` intercepts and stores equality-style relations, including partial equivalence slices. Dominance-aware lookup helpers search block-local state first and then dominating blocks.
4. `dom_oracle` adds general ordering and inequality relations, optionally registering transitive consequences when `m_do_trans_p` is enabled.
5. Query calls accept either SSA-name pairs or equivalence-class bitmaps. This lets callers benefit from canonical equivalence sets before searching explicit relation chains.
6. `path_oracle` changes the search order: local path facts are checked first, then the root oracle is consulted if no local match is found.
7. Range consumers can convert discovered facts into `relation_trio` objects for `lhs/op1/op2` reasoning, or normalize equivalence-driven ranges via `adjust_equivalence_range`.

The iteration helpers imply an additional traversal flow where clients enumerate equivalence members or all block relations, typically for diagnostics or transitive reasoning.

## Dependencies

This header depends on GCC middle-end infrastructure types that are declared elsewhere:

- SSA and tree IR: `tree`, `SSA_NAME`, `NULL_TREE`, `TREE_CODE`
- CFG and dominance context: `basic_block`, `edge`, `gimple`
- Bitmap facilities: `bitmap`, `const_bitmap`, `bitmap_iterator`, `bitmap_obstack`, `bitmap_bit_p`
- Memory arenas and vectors: `obstack`, `vec`
- Assertions/utilities: `gcc_checking_assert`, `STATIC_ASSERT`, `MIN`
- Range machinery: `vrange`

The file itself is interface-heavy and does not include implementations, so many semantics are enforced by companion `.cc` files and by callers that already operate inside GCC’s SSA/ranger subsystems.

## Integration Points

- `range_query` users are called out explicitly in the file comments: a range-query object can expose an active oracle and default to `default_relation_oracle` when none is available.
- Ranger is the primary consumer/producer described by the comments. It both records relations and uses them to sharpen range calculations transparently to clients.
- Range-ops integrations use `relation_trio` to feed three-way operand relations into transfer functions.
- CFG-sensitive passes can record facts on `gimple` or `edge` objects without directly managing dominance storage layout.
- Diagnostic or analysis passes can use the dump/debug methods and iteration macros to inspect relational state.
- `path_oracle` enables temporary speculative/path-local reasoning on top of a persistent root oracle, which is useful for branch-sensitive analyses.

## Risks

- Dominance-order assumptions are explicit in the comments. Recording facts out of dominance order could produce incomplete or incorrect intersections with previously known relations.
- Edge handling is intentionally restricted. Consumers may assume edge facts are always representable, but comments state only certain structural cases are supported.
- The relation lattice mixes full equality, inequalities, and partial equivalence widths. Callers that treat every equivalence-like result as interchangeable risk unsound conclusions.
- Many APIs require `tree` operands to be `SSA_NAME`; `value_relation::set_relation` asserts this, so misuse will fail under checking builds.
- `path_oracle::killing_def` implies path-local facts can become stale after redefinitions. Analyses that forget to kill defs risk reusing invalid relations.
- Memory management relies on obstacks and bitmap arenas tied to oracle lifetime. Long-lived or repeatedly reset analyses must ensure they use the right oracle lifecycle to avoid unbounded growth.

## Test/Build Signals

- This header contains only declarations and inline helpers, so direct build signals come from whether translation units implementing these APIs still compile after interface changes.
- Assertions such as `gcc_checking_assert` in `value_relation::set_relation` and `pe_min`, plus `STATIC_ASSERT` in `relation_trio`, indicate checking builds are expected to catch invalid relation encodings and non-SSA misuse.
- The rich `dump`/`debug` APIs and iterator macros are strong signals that GCC developers inspect these structures during debugging and likely rely on self-consistent internal invariants.
- Any tests exercising ranger, SSA range propagation, dominance-based relation inference, or path-sensitive relational reasoning are indirect validation targets for this interface.
