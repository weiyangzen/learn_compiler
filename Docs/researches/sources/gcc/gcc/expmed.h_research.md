# Research: sources/gcc/gcc/expmed.h

## Purpose

`expmed.h` is the public interface for GCC's medium-level RTL expansion helpers in `expmed.cc`. It does two jobs:

1. It defines the data structures used to model synthesized arithmetic sequences, especially constant-multiply algorithms and per-target cost tables.
2. It exposes the expansion entry points that other GCC backend code uses to lower shifts, bit-field accesses, multiplies, divides, rotates, comparisons, and store-flag operations into RTL.

The header is therefore both a cost-model contract and a backend service surface. Most of the file is inline accessors around target-specific cached state, with the actual code generation logic implemented in `expmed.cc`.

## Important APIs and Data Structures

### Constant-multiply modeling

- `enum alg_code`
  Encodes the primitive steps used by synthesized multiply-by-constant sequences, such as `alg_shift`, `alg_add_t_m2`, `alg_sub_factor`, and the sentinels `alg_zero`, `alg_m`, `alg_unknown`, `alg_impossible`.
- `enum mult_variant`
  Describes post-processing for a synthesized multiplication: no fixup, negate the result, or add the multiplicand after the main sequence.
- `struct mult_cost`
  Tracks two dimensions:
  - `cost`: total `rtx_cost` of the expression tree.
  - `latency`: critical-path cost assuming full parallelism.
- `struct algorithm`
  Stores a bounded sequence of multiply steps with:
  - aggregate `mult_cost`
  - operation count `ops`
  - arrays `op[]` and `log[]` describing the sequence
- `struct alg_hash_entry`
  Cache entry for multiply synthesis keyed by constant `t`, `machine_mode`, and speed-vs-size policy.

These types support `choose_mult_variant`, which is the main exported selector for constant-multiply strategies.

### Target cost/cache state

- `struct expmed_op_cheap`
  Boolean table indexed by optimization goal and integer/vector-integer mode.
- `struct expmed_op_costs`
  Integer cost table indexed the same way.
- `struct target_expmed`
  Central target-specific cache block containing:
  - multiply synthesis hash table `x_alg_hash`
  - cheapness flags for signed divide/mod by powers of two
  - costs for zero, add, negate, shifts, shift-add/sub, multiply, divide
  - widening multiply and high-part multiply costs
  - scalar integer conversion costs

`default_target_expmed` and `this_target_expmed` make the structure either global or switchable-per-target depending on `SWITCHABLE_TARGET`.

### Inline accessors

The header exposes many inline getters/setters such as:

- `alg_hash_entry_ptr`, `alg_hash_used_p`, `set_alg_hash_used_p`
- `expmed_mode_index`
- `set_sdiv_pow2_cheap`, `sdiv_pow2_cheap`
- `set_smod_pow2_cheap`, `smod_pow2_cheap`
- `set_zero_cost`, `zero_cost`
- `set_add_cost`, `add_cost`
- `set_neg_cost`, `neg_cost`
- `set_shift_cost`, `shift_cost`
- `set_shiftadd_cost`, `shiftadd_cost`
- `set_shiftsub0_cost`, `shiftsub0_cost`
- `set_shiftsub1_cost`, `shiftsub1_cost`
- `set_mul_cost`, `mul_cost`
- `set_sdiv_cost`, `sdiv_cost`
- `set_udiv_cost`, `udiv_cost`
- `set_mul_widen_cost`, `mul_widen_cost`
- `set_mul_highpart_cost`, `mul_highpart_cost`
- `set_convert_cost`, `convert_cost`

These inlines are performance-sensitive: callers can consult precomputed target costs without leaving the header.

### Exported expansion APIs

The bottom of the header declares the implementation entry points used elsewhere in GCC:

- arithmetic and comparison helpers:
  - `mult_by_coeff_cost`
  - `emit_cstore`
  - `negate_rtx`
  - `flip_storage_order`
  - `expand_and`
  - `emit_store_flag`
  - `emit_store_flag_force`
  - `canonicalize_comparison`
- division and shifting:
  - `choose_multiplier`
  - `expand_variable_shift`
  - `expand_shift`
  - `maybe_expand_shift`
  - `expand_divmod`
- bit-field support:
  - `store_bit_field`
  - `extract_bit_field`
  - `extract_low_bits`
- multiplication support:
  - `expand_mult`
  - `expand_mult_highpart_adjust`
  - `expmed_mult_highpart_optab`
- vector rotate lowering:
  - `expand_rotate_as_vec_perm`

## Control Flow

`expmed.h` itself contains almost no algorithmic control flow beyond indexing and assertions, but it defines the routing rules used by `expmed.cc`:

- `expmed_mode_index` maps `machine_mode` values from integer, partial-integer, and vector-integer classes into dense indexes for the cost tables.
- Accessor families derive pointers into `this_target_expmed`, then read or write the relevant target-specific slot.
- Assertions and `gcc_unreachable()` enforce that only supported mode classes enter the cost tables.

The structural implication is that all runtime expansion code in `expmed.cc` depends on these helpers for fast cost lookup, and therefore the indexing rules here directly shape which modes can participate in arithmetic synthesis.

## Dependencies

`expmed.h` depends on GCC backend-wide mode and target infrastructure rather than on standalone library code:

- `insn-codes.h` for generated instruction code identifiers.
- `machine_mode`, `scalar_int_mode`, `HOST_WIDE_INT`, `MAX_BITS_PER_WORD`, and mode-range macros from GCC core headers included before this header.
- mode-class predicates and constants such as `GET_MODE_CLASS`, `MODE_INT`, `MODE_VECTOR_INT`, `NUM_MODE_INT`, `MIN_MODE_INT`, and related mode bounds.
- GCC assertion/error utilities like `gcc_assert` and `gcc_unreachable`.

Because the header uses many backend-global types and macros without including all of their defining headers directly, it assumes inclusion from established GCC backend translation units.

## Integration Points

- `expmed.cc` is the primary implementation counterpart and consumes all of the header-defined cost structures and declarations.
- Target configuration and optab machinery populate and consume these costs through `init_expmed` and subsequent expansion calls.
- Middle-end and backend expansion code can call the exported functions to lower tree or RTL operations into target-aware instruction sequences.
- Switchable-target support integrates through `this_target_expmed`, making the same API usable across per-target state instances.

The header is therefore shared infrastructure between GCC generic expansion logic and target-specific machine descriptions.

## Risks

- Mode indexing is intentionally dense and assertion-heavy. Any mismatch between mode-class assumptions and actual caller usage will fail hard through `gcc_assert` or `gcc_unreachable`.
- Cost tables are large, multidimensional, and manually indexed. Off-by-one mistakes or unsupported-mode use would be subtle at compile time and severe at runtime.
- The multiply synthesis cache (`alg_hash_entry`) is direct-mapped, so collisions intentionally evict older entries. That is fine for performance heuristics, but it means results are opportunistic rather than stable.
- Many APIs expose target-sensitive behavior through simple scalar parameters like `speed` and `mode`. Incorrect caller assumptions about optimization mode or operand class can materially change expansion quality.
- The header relies on surrounding include order for many foundational definitions. Refactoring include boundaries in GCC can break it indirectly.

## Test/Build Signals

- The header is guarded by `#ifndef EXPMED_H`, so one immediate build signal is successful repeated inclusion without redefinition.
- Inline functions contain `gcc_assert` and `gcc_unreachable`, which act as debug/runtime validation signals for invalid mode usage.
- The declared API surface strongly implies that correctness is exercised indirectly through GCC code generation tests for:
  - bit-field load/store expansion
  - shift and rotate lowering
  - constant multiply/divide optimization
  - comparison/store-flag formation
  - vector extract/set and rotate expansion
- Build compatibility depends on generated `insn-codes.h` and on the surrounding GCC backend headers being present in the expected order.

In practice, this header’s health signal is not standalone execution but whether `expmed.cc` and its callers compile cleanly and backend regression tests continue to pass across targets and mode families.
