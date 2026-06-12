# Research: sources/gcc/gcc/graphite.h

## Purpose
This header defines Graphite's public in-memory model and cross-file API surface. It is the contract shared by SCoP detection, polyhedral lowering, ISL scheduling, AST regeneration, and debug/dump utilities.

## Important APIs/Data Structures
- Core pointer typedefs: `poly_dr_p`, `poly_bb_p`, `scop_p`.
- `poly_dr_type`: distinguishes `PDR_READ`, `PDR_WRITE`, and `PDR_MAY_WRITE`.
- `struct poly_dr`:
  - unique `id`
  - original `gimple *stmt`
  - owning `poly_bb_p`
  - ISL access relation `isl_map *accesses`
  - `isl_set *subscript_sizes`
- `struct poly_bb`:
  - original `gimple_poly_bb_p black_box`
  - owning `scop_p`
  - `isl_set *domain`
  - `isl_set *iterators`
  - `vec<poly_dr_p> drs`
  - `basic_block new_bb`
- `struct dr_info`: links a GCC `data_reference_p` with its owning `poly_bb` and computed alias-set ID.
- `struct scop`:
  - `sese_info_p scop_info`
  - parameter count and alias-set range
  - `vec<poly_bb_p> pbbs`
  - `vec<dr_info> drs`
  - `isl_set *param_context`
  - `isl_ctx *isl_context`
  - `isl_schedule *original_schedule`
  - `isl_schedule *transformed_schedule`
  - `isl_union_map *dependence`
- Inline helpers for parameter counts, loop/basic-block extraction, and `pdr_*_p` predicates.
- Public cross-file functions for creation, debug printing, dependence queries, polyhedral build, AST regeneration, SCoP discovery, and SCEV caching.

## Control Flow
As a header, this file does not execute logic itself, but it defines the data flow between Graphite phases. `build_scops` produces `scop` objects populated with region, parameter, and raw data-reference information. `build_poly_scop` fills in domains, accesses, contexts, and `original_schedule`. `apply_poly_transforms` updates `transformed_schedule`. `graphite_regenerate_ast_isl` consumes the result to rewrite GIMPLE. Debug printers and dependence helpers can inspect objects at each stage.

## Dependencies
- Includes `sese.h`, so Graphite is explicitly anchored on GCC's SESE region abstraction.
- Assumes GCC IR types such as `gimple`, `basic_block`, `loop_p`, `tree`, `data_reference_p`, and `gimple_poly_bb_p`.
- Assumes ISL types (`isl_set`, `isl_map`, `isl_schedule`, `isl_union_map`, `isl_aff`, `isl_constraint`, `isl_ast_node`).

## Integration Points
- This header is the stable handshake between all Graphite `.cc` files in this work item.
- Non-Graphite consumers can use the declared dump and debug APIs without needing to know object layout details.
- `carries_deps` and `scop_get_dependences` bridge the schedule/dependence analysis side with AST code generation and loop parallelization decisions.

## Risks
- The header exposes many raw pointers and manual-lifetime fields; there is no RAII protection around ISL or GCC-owned objects.
- Some macros are intentionally thin wrappers over fields, while others such as `PDR_ACCESSES` are suspiciously defined as `NULL`, which is easy to misuse if taken as a real accessor.
- Because all major Graphite files share these structs directly, even small layout changes have broad blast radius.

## Test/Build Signals
- No direct tests; its correctness is inferred from successful compilation and integration of all Graphite phases.
- The large number of debug/print declarations shows this header is designed for dump-heavy debugging and regression triage.
