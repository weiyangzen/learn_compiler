# Research: sources/gcc/gcc/config/i386/x86-tune-costs.h

## Purpose
This header is the central data catalog for GCC's x86 backend cost modeling. It defines per-microarchitecture `processor_costs` objects and associated `stringop_algs` tables that encode relative costs for register moves, loads/stores, arithmetic, vector operations, branches, caches, prefetch behavior, alignment preferences, and inline/libcall thresholds for `memcpy`/`memset` expansion. The file is declarative rather than algorithmic: its main job is to expose tuned constants that later target-selection code can bind to the active CPU tuning model.

## Important APIs/data structures
- `COSTS_N_BYTES(N)` converts a byte count into the same abstract cost scale used by size tuning.
- `DUMMY_STRINGOP_ALGS` provides a minimal fallback string-operation policy that resolves to `libcall`.
- `stringop_algs` instances such as `ix86_size_memcpy`, `core_memcpy`, `bdver_memcpy`, `skylake_memcpy`, and similar `memset` tables encode algorithm-selection thresholds for 32-bit and 64-bit modes.
- `struct processor_costs` objects are the real exports of the file. Examples visible in this subset include `ix86_size_cost`, `i386_cost`, `i486_cost`, `pentium_cost`, `bdver_cost`, `atom_cost`, `slm_cost`, `generic_cost`, `core_cost`, `c86_4g_m4_cost`, `c86_4g_m6_cost`, and `c86_4g_m7_cost`.
- Each `processor_costs` initializer contains several logical regions:
  - Register allocator costs for integer, FP, MMX, SSE, and mask register moves/loads/stores.
  - Scalar and vector instruction costs for add/lea/shifts/mul/div/conversions and gather/scatter-style operations.
  - Memory hierarchy signals such as L1/L2 sizes, prefetch block size, and parallel prefetch count.
  - Branch and floating-point costs, reassociation preferences, vectorizer unroll hints, and stringop/alignment policies.

## Control flow
There is almost no imperative control flow in this file. Runtime behavior comes from static initialization:
- Preprocessor macros define reusable cost encodings.
- `stringop_algs` arrays are initialized first so later cost tables can reference them.
- Each target-specific `processor_costs` object is fully initialized inline.
- Some models reuse earlier definitions directly, such as `c86_4g_m6_cost = c86_4g_m4_cost`, which shows intentional aliasing rather than duplication.
- Selection among these tables happens outside this file, so this header acts as a passive source of tuning data rather than an active policy engine.

## Dependencies
- The file assumes the x86 backend has already defined `struct processor_costs`, `stringop_algs`, `COSTS_N_INSNS`, and the stringop algorithm enumerators such as `libcall`, `rep_prefix_4_byte`, `rep_prefix_8_byte`, `loop`, and `unrolled_loop`.
- It depends on the surrounding i386 target headers for operand mode conventions and interpretation of cache/alignment fields.
- Many entries reflect assumptions used by other optimizers, especially register allocation, instruction costing, loop unrolling, vectorization, and stringop expansion.

## Integration points
- Register allocation uses the embedded register move/load/store substructure to bias spill, reload, and copy decisions.
- RTL expansion and combine cost queries consume arithmetic and memory-operation costs when choosing instruction forms.
- The autovectorizer uses reassociation multipliers, FMA/DOT/SAD latency-throughput products, and unroll limits from each table.
- String operation expansion uses the per-model `memcpy` and `memset` `stringop_algs` tables to choose between inline loops, REP-prefixed sequences, and libcalls.
- Alignment and branch-cost fields feed loop layout and branch prediction heuristics in the x86 backend.

## Risks
- This file is unusually large and densely repetitive, so copy/paste drift between nearby CPU models is an obvious maintenance risk.
- The meaning of each numeric slot is positional. Any upstream struct layout change would silently invalidate large portions of the file if not updated carefully.
- Several comments explicitly admit approximation, for example Core division costs compensating for missing parallelism modeling. That means consumers may treat these constants as more precise than they really are.
- Direct aliases such as `c86_4g_m6_cost = c86_4g_m4_cost` reduce duplication but also hide divergence if the microarchitectures later need separate tuning.
- Stringop thresholds are particularly sensitive: a wrong cutoff can change code size, alignment, cache behavior, and ABI-visible libcall usage patterns.

## Test/build signals
- Build signal: because this file is mostly static initializers, breakage usually appears as compile-time type or initializer errors if `processor_costs` or `stringop_algs` definitions drift.
- Build signal: comments and field groupings suggest this header is tightly coupled to the exact order of `struct processor_costs`; successful compilation is an important structural check.
- Runtime-quality signal: backend tests that compare generated assembly for `-mtune=` variants, vectorization decisions, stringop expansion, or loop alignment are the likely regressions detectors.
- Runtime-quality signal: SPEC-style performance baselines matter here because many comments justify values by code-generation tradeoffs rather than strict hardware formulas.
