# Research: sources/gcc/gcc/graphite-sese-to-poly.cc

## Purpose
This file lowers a detected SESE-based SCoP from GCC/SSA concepts into Graphite's ISL-backed polyhedral representation. It builds parameter contexts, iteration domains, access relations for memory and scalar references, and the original ISL schedule that mirrors the source execution order.

## Important APIs/Data Structures
- Public entry point: `build_poly_scop (scop_p)`.
- Affine extraction helpers:
  - `extract_affine`
  - `extract_affine_chrec`
  - `extract_affine_mul`
  - `extract_affine_name/int/wi`
  - `wrap`
- Domain construction helpers:
  - `add_loop_constraints`
  - `build_iteration_domains`
  - `add_conditions_to_domain`
  - `build_scop_context`
- Access construction helpers:
  - `build_poly_dr`
  - `build_poly_sr`
  - `pdr_add_alias_set`
  - `pdr_add_memory_accesses`
  - `pdr_add_data_dimensions`
- Schedule builders:
  - `build_original_schedule`
  - `build_schedule_pbb`
  - `build_schedule_loop`
  - `build_schedule_loop_nest`
  - `add_loop_schedule`

## Control Flow
`build_poly_scop` is the orchestrator. It temporarily switches ISL into continue-on-error mode, builds the parameter context, computes iteration domains for all PBBs, constructs polyhedral memory and scalar references, and then assembles `scop->original_schedule`. Any ISL error turns into a missed-optimization signal and a false return.

Affine extraction is the foundational step. `extract_affine` recursively translates GCC trees and SCEV-like CHRECs into `isl_pw_aff` objects over the current set/parameter space. It handles arithmetic, conversions, signed/unsigned wrapping semantics, pointer arithmetic, and region parameters. This logic is reused for loop bounds, conditions, and access functions.

Domain construction proceeds loop-nest by loop-nest. `build_scop_context` creates parameter dimensions and constrains them using type/range information. `build_iteration_domains` recursively groups PBBs by surrounding loops and calls `add_loop_constraints` to add loop-IV dimensions, lower bounds, upper bounds from latch-execution counts, and some approximate parameter constraints derived from max executions. `add_conditions_to_domain` intersects each PBB domain with path predicates accumulated during SCoP detection.

Access construction has two paths. `build_poly_dr` turns memory data references into ISL maps whose output dimensions begin with an alias-set coordinate followed by subscript coordinates; a companion `subscript_sizes` set constrains valid element ranges. `build_poly_sr` models cross-basic-block scalar reads and writes as zero-subscript accesses in disjoint alias sets above the memory alias-set range.

Schedule construction rebuilds original execution order structurally from the sorted `pbbs`. It sequences statements and nested loop schedules, then inserts partial schedules corresponding to loop iterators so ISL can later optimize from a faithful source schedule.

## Dependencies
- GCC tree/SCEV APIs, loop trip-count analysis, and range-query support.
- ISL set/map/pw_aff/schedule APIs for all polyhedral construction.
- SCoP metadata from `graphite-scop-detection.cc`: collected parameters, conditions, alias sets, scalar refs, and sorted PBB order.
- Graphite object constructors and printers from `graphite-poly.cc`.

## Integration Points
- Consumes `scop->pbbs`, `scop->drs`, and parameter lists produced by SCoP detection.
- Produces the polyhedral fields used by every later Graphite phase:
  - `poly_bb::domain`
  - `poly_bb::iterators`
  - `poly_dr::accesses`
  - `poly_dr::subscript_sizes`
  - `scop->param_context`
  - `scop->original_schedule`
- The original schedule is the baseline against which `graphite-optimize-isl.cc` compares transformed schedules.

## Risks
- Correctness depends heavily on affine extraction preserving GCC signedness, conversion, and wrapping semantics; this is one of the most delicate parts of the pipeline.
- Loop-bound modeling relies on `number_of_latch_executions` and extra approximating constraints; if SCEV precision changes, domains can become too weak or fail entirely.
- Scalar references are represented as pseudo-array accesses distinguished only by alias-set IDs, which is pragmatic but coarse.
- `bounds_are_valid` is intentionally conservative for flexible arrays and odd front-end bounds, so some useful access-size constraints are dropped.

## Test/Build Signals
- Compiled only with `HAVE_isl`.
- Emits many domain/schedule/access dump messages, showing that textual ISL dumps are a first-class debugging surface.
- No local selftests; validation comes from later dependence computation, scheduling, AST generation, and end-to-end Graphite regression coverage.
