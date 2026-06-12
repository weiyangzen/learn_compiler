# Research: sources/gcc/gcc/tree-vect-data-refs.cc

## Purpose

`tree-vect-data-refs.cc` is GCC's vectorizer-side implementation for discovering, classifying, and preparing memory accesses for loop and basic-block vectorization. It sits between generic data-reference analysis and later vector code generation. The file decides whether a set of loads and stores is vectorizable, computes alias and dependence constraints, derives alignment and peeling/versioning strategies, recognizes grouped/interleaved and gather/scatter accesses, and provides helper routines that lower vector memory operations into GIMPLE-friendly temporaries, pointers, and internal-function calls.

At a high level, the file answers three questions for the vectorizer:

1. What memory references exist in the candidate region, and what scalar/vector types describe them?
2. Can those references be reordered, grouped, peeled, versioned, or realigned without violating scalar semantics?
3. Which target-supported vector memory primitive should later lowering use for each access pattern?

## Important APIs and Data Structures

### Core entry points

- `vect_analyze_data_refs(vec_info *vinfo, bool *fatal)`: top-level discovery pass for data references in a loop or BB vectorization region.
- `vect_analyze_data_ref_dependences(loop_vec_info, unsigned int *max_vf)`: validates loop memory dependences and can reduce the legal vectorization factor or request runtime alias/versioning checks.
- `vect_analyze_data_refs_alignment(loop_vec_info)`: computes per-reference alignment and records alignment-enhancement opportunities.
- `vect_enhance_data_refs_alignment(loop_vec_info)`: chooses peeling and/or runtime alignment versioning based on target support and cost heuristics.
- `vect_analyze_data_ref_accesses(vec_info *, vec<int> *dataref_groups)`: classifies access patterns, builds interleaving groups, and rejects unsupported memory patterns.
- `vect_prune_runtime_alias_test_list(loop_vec_info)`: compresses runtime alias/versioning checks into a smaller set of segment/bounds tests.

### Access- and dependence-related helpers

- `vect_find_stmt_data_reference(...)`: extracts exactly one supported `data_reference` from a statement, rejecting volatile, throwing, multi-reference, unsupported call, constant-base, and unsupported bitfield cases.
- `vect_analyze_data_ref_dependence(...)`: analyzes one `data_dependence_relation` (DDR), handling known, unknown, zero-distance, reversed, and possibly independent dependences.
- `vect_analyze_early_break_dependences(...)`: special-case validation for early-break loop vectorization where stores may be moved across CFG edges.
- `vect_preserves_scalar_order_p(...)`: checks whether grouped/interleaved vector lowering preserves the original relative order of two accesses.
- `vect_mark_for_runtime_alias_test(...)`, `vect_check_nonzero_value(...)`, `vect_check_lower_bound(...)`: accumulate runtime checks into `loop_vec_info`.

### Alignment and peeling helpers

- `vect_record_base_alignments(...)`: pools unconditional base-alignment facts across references with the same base.
- `vect_compute_data_ref_alignment(...)`: derives `dr_vec_info` misalignment and target alignment requirements.
- `dr_misalignment(...)`: returns the effective misalignment for a reference, including group-relative and caller-supplied offsets.
- `vector_alignment_reachable_p(...)`: checks whether peeling can plausibly force alignment.
- `vect_peeling_supportable(...)`: asks whether peeling alone or peeling-plus-versioning can make all relevant accesses legal.
- `vect_update_misalignment_for_peel(...)`: rewrites cached misalignment facts after a chosen peel.
- `vect_supportable_dr_alignment(...)`: central target query that maps an access to `dr_aligned`, explicit realignment, unaligned-supported, or unaligned-unsupported handling.

### Gather/scatter and grouped-access support

- `vect_check_gather_scatter(...)`: recognizes non-affine accesses that can be implemented by target gather/scatter builtins or internal functions.
- `vect_gather_scatter_fn_p(...)`: searches for a legal gather/scatter internal function, offset vector type, and scale.
- `vect_grouped_load_supported(...)` / `vect_grouped_store_supported(...)`: check whether required lane permutations exist for interleaved loads/stores.
- `vect_load_lanes_supported(...)` / `vect_store_lanes_supported(...)`: query lane-load/store internal functions.

### Lowering/codegen support

- `vect_get_new_vect_var(...)`, `vect_get_new_vect_var_1(...)`, `vect_get_new_vect_var(...)`-related helpers create vector temporaries.
- `vect_create_addr_base_for_vector_ref(...)`: forms the scalar base address expression used for vector memory references.
- `vect_create_data_ref_ptr(...)`: materializes or updates the pointer used by vectorized memory accesses.
- `bump_vector_ptr(...)`: advances the pointer after a vector memory operation.
- `vect_setup_realignment(...)`: creates preheader/in-loop support for explicit realignment loads.
- `vect_create_destination_var(...)`, `vect_copy_ref_info(...)`: preserve MEM_REF alias metadata and create vector SSA destinations.

### Key data structures and metadata carriers

- `vec_info`, `loop_vec_info`, `bb_vec_info`: region-wide vectorization state; this file writes back discovered references, alias checks, lower bounds, alignment facts, and chosen peeling/versioning options.
- `stmt_vec_info`: per-statement vectorization metadata, including vectype, relevance, grouped-access links, gather/scatter flags, safe-speculation state, and insertion/lowering details.
- `dr_vec_info`: per-data-reference vector metadata, including `data_reference *dr`, computed misalignment, target alignment, pooled base-decl alignment forcing, and group id.
- `data_reference`: scalar evolution and alias description of one memory access (`DR_REF`, `DR_BASE_ADDRESS`, `DR_OFFSET`, `DR_INIT`, `DR_STEP`, etc.).
- `data_dependence_relation` / `ddr_p`: dependence summary between two references, including distance vectors and runtime-versioning eligibility.
- `gather_scatter_config` and `gather_scatter_info`: internal-function and offset-shape descriptors for gather/scatter lowering.
- `dr_with_seg_len` and `dr_with_seg_len_pair_t`: compressed alias-check representations used by runtime versioning.
- `_vect_peel_info` and `_vect_peel_extended_info`: peeling candidate/cost records keyed by peel count.

## Control Flow

### 1. Data-reference discovery

`vect_analyze_data_refs` drives the front of the pipeline. It walks statements in the selected loop/BB, calls `vect_find_stmt_data_reference`, stores successful `data_reference` objects into shared vectorizer state, and derives the smallest scalar type for each statement with `vect_get_smallest_scalar_type`. Discovery explicitly rejects problematic statements early: volatile accesses, throwing statements, unsupported calls, unsupported bitfields, multiple DRs per statement, or malformed base/step information.

### 2. Dependence analysis and runtime-check accumulation

For loops, `vect_analyze_data_ref_dependences` populates `LOOP_VINFO_DDRS` using `compute_all_dependences` if needed and then runs `vect_analyze_data_ref_dependence` on each DDR.

That per-pair routine has several decision branches:

- Accept immediately for read-read pairs, self-equivalent accesses, same supported group, or disambiguated anti-dependences.
- Reject gather/scatter dependence ambiguity unless `safelen` lets the vectorizer assume independence.
- For `chrec_dont_know` or missing distance vectors, request runtime alias versioning through `vect_mark_for_runtime_alias_test`.
- For zero-distance dependences, verify grouped lowering preserves scalar order and possibly require runtime nonzero-step checks.
- For reversed/negative dependences, record minimum negative distance for later unrolling/copying limits.
- For positive distances, shrink `max_vf` when legal or reject vectorization when the chosen vectorization factor would violate the dependence.

Early-break loops take an additional path through `vect_analyze_early_break_dependences`, which scans backward through CFG predecessors, records movable stores and vuses, checks for trapping statements, and rejects overlapping load/store motion across the early-exit boundary.

After dependence acceptance, `vect_prune_runtime_alias_test_list` transforms raw may-alias DDRs into a tighter runtime check set. It can:

- eliminate checks that become irrelevant once `VF` is known,
- replace some alias conditions with lower-bound checks on symbolic strides,
- fold group members to group leaders,
- resolve some equal-base equal-offset constant-step cases at compile time,
- canonicalize segment-based alias comparisons,
- and reject the loop if the remaining check count exceeds cost-model or `--param vect-max-version-for-alias-checks` limits.

### 3. Alignment computation and enhancement

`vect_analyze_data_refs_alignment` invokes `vect_record_base_alignments` and then computes each access's misalignment via `vect_compute_data_ref_alignment`.

That routine:

- initializes misalignment as unknown,
- skips gather/scatter,
- derives preferred target vector alignment,
- increases alignment demands for early-break speculative reads when needed,
- checks whether step evolution preserves a stable misalignment across the vectorized loop and any inherited epilogues,
- optionally reuses stronger pooled base-alignment facts,
- may mark a base declaration for forced alignment when the backend permits it,
- and finally records a constant byte misalignment when enough compile-time information exists.

`vect_enhance_data_refs_alignment` then decides whether to leave accesses as-is, peel, version, or do both. Its flow is:

1. Sort references by related alignment shape.
2. Estimate how many sibling references become aligned if one reference is peeled into alignment.
3. Build candidate peel counts for known-misalignment references and score unknown-misalignment references heuristically.
4. Check whether loop structure allows peeling at all.
5. Compare peeling vs no-peeling using inside/outside costs.
6. If peeling wins, test whether it fully legalizes accesses or needs runtime mutual-alignment versioning.
7. Otherwise, try pure versioning for unknown unsupported misalignment when cost model and target constraints allow it.
8. Update `loop_vec_info` fields such as `LOOP_VINFO_UNALIGNED_DR`, `LOOP_VINFO_PEELING_FOR_ALIGNMENT`, `LOOP_VINFO_MAY_MISALIGN_STMTS`, and `LOOP_VINFO_ALLOW_MUTUAL_ALIGNMENT`.

### 4. Access-pattern classification

`vect_analyze_data_ref_accesses` sorts data references into per-BB or caller-supplied groups, builds interleaving chains, fixes duplicate entries heuristically, and then validates each reference with `vect_analyze_data_ref_access`.

Important consequences of this phase:

- compatible adjacent equal-step accesses become grouped/interleaved loads or stores,
- some grouped loads are flagged as SLP-only,
- gaps, incompatible types, nonconstant `DR_INIT`, nonmatching steps, or oversized distances break grouping,
- unsupported access patterns fail the loop or mark BB statements nonvectorizable.

### 5. Gather/scatter recognition

For non-affine accesses, `vect_check_gather_scatter` attempts to decompose the address into:

- a loop-invariant base,
- a loop-varying offset SSA name,
- and a supported scale.

It strips invariant additions/subtractions out of the offset tree, inspects widening conversions, and then chooses either an internal gather/scatter function or a backend builtin. The helper `vect_gather_scatter_fn_p` evaluates several offset precisions, signedness choices, and fallback scales before returning a concrete implementation plan.

### 6. Lowering helpers for later vector code generation

The file also contains codegen support that later vectorization stages call directly:

- pointer and address creation (`vect_create_addr_base_for_vector_ref`, `vect_create_data_ref_ptr`, `bump_vector_ptr`),
- destination SSA creation (`vect_create_destination_var`),
- explicit realignment setup (`vect_setup_realignment`),
- support checks for grouped loads/stores and lane operations.

These routines bridge the analysis metadata in `stmt_vec_info`/`dr_vec_info` to actual GIMPLE vector memory operations and preserve alias metadata with `vect_copy_ref_info`.

## Dependencies

### Internal GCC dependencies

The file is tightly coupled to GCC middle-end and vectorizer infrastructure:

- GIMPLE and SSA APIs from headers such as `gimple.h`, `gimple-iterator.h`, `ssa.h`, `tree-cfg.h`.
- Loop, CFG, and scalar-evolution analysis from `tree-ssa-loop.h`, `cfgloop.h`, `tree-scalar-evolution.h`, `tree-ssa-loop-manip.h`, `tree-ssa-loop-ivopts.h`.
- Data-reference and alias machinery via `tree-vectorizer.h`, `alias.h`, and DDR/data-ref helpers.
- Target hooks and optabs from `target.h`, `optabs-tree.h`, `optabs-query.h`, `internal-fn.h`.
- Diagnostic plumbing through `dumpfile.h` and `pretty-print.h`.

### Externalized backend contracts

Many decisions defer to target hooks or backend capabilities:

- `targetm.vectorize.preferred_vector_alignment`
- `targetm.vectorize.support_vector_misalignment`
- `targetm.vectorize.vector_alignment_reachable`
- `targetm.vectorize.builtin_mask_for_load`
- `targetm.vectorize.builtin_gather` / `builtin_scatter`
- `targetm.array_mode` / `targetm.array_mode_supported_p`
- optab availability via `convert_optab_handler`, `can_implement_p`, and `internal_gather_scatter_fn_supported_p`

As a result, the same source-level access pattern can be accepted, peeled, versioned, or rejected depending on backend vector ISA support.

## Integration Points

- `tree-vectorizer` analysis pipeline: this file is the memory-analysis spine for loop and BB vectorization and feeds legality and transformation choices to later vectorization phases.
- Dependence infrastructure: uses `compute_all_dependences`, `initialize_data_dependence_relation`, and `find_data_references_in_stmt`; downstream phases consume the cached DDR and DR metadata it populates.
- Loop transformation/versioning: alignment peeling and runtime alias checks are not emitted here, but the chosen policies are encoded in `loop_vec_info` for later loop duplication/versioning passes.
- Cost model: consults loop cost modes (`VERY_CHEAP`, `CHEAP`, unlimited) and memory cost helpers to decide whether alignment enhancement is worth it.
- Target lowering: grouped access support, gather/scatter selection, load/store lanes support, and explicit realignment setup are all direct integration points with backend vector capabilities.
- Early-break vectorization: cooperates with later CFG duplication logic by precomputing movable stores, destination BBs, and vuse rewrites.

## Risks

### Semantic-risk areas

- Grouped/interleaved reordering is fragile. `vect_preserves_scalar_order_p` exists because moving grouped loads/stores to the first/last scalar position can silently break zero-distance RAW/WAR/WAW relations if order is not preserved.
- Early-break support is intentionally conservative but still complex: it rewrites side-effect placement across CFG boundaries and depends on careful vuse/vdef bookkeeping and trap checks.
- Alignment enhancement can mutate analysis-time state by marking declarations for stronger alignment. That is explicitly allowed here but makes the file one of the few analysis components with code-affecting side effects.
- Runtime alias pruning mixes compile-time range reasoning, step-bound checks, and grouped-access canonicalization. Mistakes here would produce unsound versioning predicates rather than simple missed optimizations.

### Precision and maintainability risks

- The file encodes many heuristics and target-dependent fallbacks, especially for peeling, gather/scatter selection, and grouped accesses. Behavioral changes can be subtle and architecture-specific.
- Large sections rely on invariants stored indirectly in `stmt_vec_info`, `dr_vec_info`, and `loop_vec_info`; invalidation or incomplete initialization in surrounding passes would be hard to diagnose.
- Variable-length vectors and outer-loop vectorization complicate alignment reasoning; several paths explicitly degrade to unknown misalignment or reject support in those cases.
- The file is large and multi-purpose, combining legality, profitability heuristics, and lowering helpers in one translation unit, which raises the risk of cross-feature regressions.

## Test/Build Signals

### Build and diagnostic signals visible from the file

- The file is full of `dump_printf_loc` notes and missed-optimization messages, so `-fdump-tree-vect-details` style dumps are the primary observability mechanism for its decisions.
- Many failure paths return `opt_result::failure_at(...)` with specific text such as unsupported alias checks, complicated access patterns, trapping statements, unsupported bitfields, or excessive runtime versioning checks.
- Internal consistency relies on `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable`, especially around grouped accesses, alignment invariants, and vectorization-phase assumptions.

### What changes here should be validated against

- GCC vectorizer regression tests covering loop vectorization, SLP, alias versioning, early-break vectorization, gather/scatter lowering, grouped/interleaved accesses, and misalignment handling.
- Target-specific tests for architectures with and without realignment support, gather/scatter IFNs, lane load/store support, and variable-length vector modes.
- Dump-based tests that assert precise vectorizer diagnostics, since many behavioral differences manifest first as changed vectorization notes rather than incorrect assembly.

### Practical signal summary

If this file changes, the strongest signals are:

- changed vectorizer legality/profitability dumps,
- changed runtime versioning/peeling decisions,
- changed selection of gather/scatter or realignment schemes,
- and target-specific regressions in memory-heavy vectorization tests.
