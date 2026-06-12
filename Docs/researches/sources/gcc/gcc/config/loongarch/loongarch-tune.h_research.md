# Research: sources/gcc/gcc/config/loongarch/loongarch-tune.h

## Purpose

This header defines the microarchitecture tuning data structures used by the LoongArch backend. Rather than implementing tuning policy directly, it specifies the structured records that hold instruction costs, cache geometry, and preferred alignment settings for each supported CPU tuning profile.

## Important APIs and Data Structures

- `struct loongarch_rtx_cost_data` stores cost-model fields used by instruction selection and optimization heuristics: floating-point arithmetic/division costs, integer multiply/divide costs, register move costs, branch cost, address computation cost, and memory latency.
- `loongarch_rtx_cost_data()` is a default constructor implemented elsewhere (`loongarch-def.cc` according to the comment), so this header declares the shape and fluent mutators but not the initialization policy.
- The chainable setter methods like `fp_add_`, `fp_mult_sf_`, `int_div_di_`, `branch_cost_`, and `memory_latency_` allow declarative table construction when populating per-CPU tuning arrays.
- `extern const struct loongarch_rtx_cost_data loongarch_rtx_cost_optimize_size` exports the special cost profile used for size optimization.
- `struct loongarch_cache` records L1 line size, L1/L2 sizes, and simultaneous prefetch capacity, again with fluent setters for table initialization.
- `struct loongarch_align` stores default alignment strings for functions, loops, jumps, and labels, matching GCC's `-falign-*` option syntax.
- `#include "loongarch-def-array.h"` suggests that these structs are used in generated or table-heavy definitions elsewhere in the target.

## Control Flow

1. There is no runtime algorithmic control flow in this header.
2. Backend definition files construct static instances of these structs, typically by default construction followed by chained setter calls.
3. Later, option-resolution code in `loongarch-opts.cc` indexes the resulting arrays by `cpu_tune` to choose costs, cache parameters, and alignment defaults.

## Dependencies

- Depends on `loongarch-def-array.h`, likely for array helper macros or generated declarations used alongside these structs.
- The constructor comment points to `loongarch-def.cc` as the implementation home for default cost initialization.
- Consumers include `loongarch-opts.cc` and any tuning-table definition files that instantiate per-CPU data.

## Integration Points

- `loongarch_cost` in `loongarch-opts.cc` ultimately points at one `loongarch_rtx_cost_data` instance defined with this schema.
- Cache records feed GCC param defaults such as L1/L2 sizes and simultaneous prefetch count.
- Alignment records feed default values for `-falign-functions`, `-falign-loops`, `-falign-jumps`, and `-falign-labels` when users did not override them.
- The fluent setters make the target's tuning tables readable and compact, which matters because those tables are effectively part of the backend's performance contract.

## Risks

- These structs are simple, but they are semantically important. Wrong default values or mis-specified units would bias costing and prefetch heuristics without causing compile-time failures.
- The fluent setters return by value, which is convenient for static initialization but requires consistency from callers; unusual use outside table construction could introduce copies unexpectedly.
- `loongarch_align` stores raw `const char *` option strings. Those strings must remain valid and must match GCC's alignment-option grammar exactly.
- The header exposes policy shape but not invariants; for example, there is no type-level enforcement that cache sizes are positive or that branch costs align with the active architecture.

## Test and Build Signals

- Build-time validation comes from successful compilation of the tuning-table definitions that use these constructors and setters.
- Runtime/codegen validation is indirect: branch cost, address cost, cache sizes, and alignments affect optimization behavior and therefore need tests or benchmarking to catch regressions.
- The comment that alignment values should be benchmark-derived is an important maintenance signal: changes here are expected to be performance-sensitive, not merely syntactic.
- `loongarch_rtx_cost_optimize_size` is a distinct exported profile, which signals that tests comparing `-Os` / `-Oz` style behavior against speed-tuned builds are relevant to this data model.
