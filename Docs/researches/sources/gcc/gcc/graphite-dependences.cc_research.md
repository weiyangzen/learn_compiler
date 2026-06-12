# Research: sources/gcc/gcc/graphite-dependences.cc

## Purpose
`graphite-dependences.cc` computes polyhedral data dependences for Graphite SCoPs using ISL. It builds read/write access relations from polyhedral data references, normalizes schedules, checks whether a schedule carries dependences, and materializes combined dependence relations back onto the `scop`.

## Important APIs/data structures
- `constrain_domain` intersects an `isl_map` domain with a set while preserving tuple identity.
- `add_pdr_constraints` augments a `poly_dr` access relation with subscript-size and basic-block domain constraints.
- `scop_get_reads_and_writes` partitions all accesses in a `scop` into `reads`, `must_writes`, and `may_writes`.
- `extend_schedule`, assisted by `max_number_of_out_dimensions`, `extend_map`, and `extend_schedule_1`, pads schedule relations to uniform output dimensionality.
- `apply_schedule_on_deps` applies a schedule to both sides of a dependence relation.
- `carries_deps` checks whether dependences remain lexicographically carried at a given depth.
- `scop_get_dependences` is the main exported routine that computes RAW, WAR, and WAW dependences and stores their union in `scop->dependence`.

## Control flow
- All code is compiled only under `HAVE_isl`.
- `scop_get_dependences` exits immediately if `scop->dependence` is already populated.
- It creates empty union maps in the SCoP parameter space, then `scop_get_reads_and_writes` walks each polyhedral basic block and data reference, adding constrained access maps to the appropriate union map and optionally dumping intermediate state.
- Dependence computation uses ISL flow analysis twice:
  once from reads to writes to compute RAW,
  once from writes to writes/reads to compute WAW and WAR.
- WAR is post-processed by subtracting WAW, then all dependence classes are coalesced and unioned into a single `scop->dependence`.
- `carries_deps` applies the schedule, constructs a lexicographic relation that fixes earlier dimensions and enforces `in + 1 <= out` at the queried depth, intersects it with transformed dependences, and reports whether the result is non-empty.

## Dependencies
- Includes extensive Graphite/GIMPLE/loop infrastructure plus ISL headers through `graphite.h`.
- Uses `scop_p`, `poly_bb_p`, `poly_dr_p`, and helper predicates like `pdr_read_p`, `pdr_write_p`, and `pdr_may_write_p`.
- Depends on `dump_file` and Graphite print helpers for diagnostics.

## Integration points
- This file feeds Graphite scheduling and legality checks: `scop->dependence` and `carries_deps` are central to determining whether loop transformations preserve semantics.
- It bridges GCC’s polyhedral representation of accesses to ISL’s dependence-analysis APIs.
- Schedule extension logic ensures mixed-dimensional schedules can still be compared/transformed consistently.

## Risks
- The code is correctness-critical for loop transformation legality. Incorrect dependence computation can authorize invalid Graphite transforms.
- It depends on several representation invariants:
  SCoP domains, subscript-size constraints, original schedule availability, and ISL tuple identities all must remain coherent.
- ISL APIs are powerful but subtle; ownership/coalescing mistakes can become either memory issues or silent relation mismatches.
- Debug output strings contain explanatory documentation, which helps inspection but also suggests the data model is nontrivial to interpret correctly.

## Test/build signals
- This file is gated by `HAVE_isl`; build coverage depends on Graphite-enabled configurations.
- Successful Graphite legality checks and transformed-loop correctness are the real validation signals.
- The optional `dump_file` traces for data references and dependences are strong debugging signals when schedule legality changes unexpectedly.
