# Research: sources/gcc/gcc/expmed.cc

## Purpose

`expmed.cc` is GCC's medium-level RTL expansion engine for arithmetic operations that sit between generic tree semantics and target-specific instruction patterns. It lowers operations such as bit-field access, shifts, rotates, multiplication, high-part multiplication, division/modulo, logical-and, compare-to-flag production, and some RTL-to-tree reconstruction into target-aware RTL sequences.

The file is heavily cost-driven. It consults the `target_expmed` tables from `expmed.h`, probes optabs and generated insn codes, and chooses among direct instructions, widened operations, synthesized shift/add sequences, conditional-move sequences, or branchy fallbacks depending on the target and optimization goal.

## Important APIs and Data Structures

### Target initialization and shared state

- `default_target_expmed` and optional `this_target_expmed`
  Hold the per-target cached arithmetic costs and multiply synthesis state.
- `struct init_expmed_rtl`
  Temporary bundle of representative RTL expressions used by `init_expmed` to query target costs with `set_src_cost`.
- `init_expmed`
  Precomputes costs for zero, add, negate, shifts, shift-add/sub, multiply, divide, widening multiply, high-part multiply, and conversions for every supported integer, partial-integer, and vector-integer mode.

This initialization phase is the foundation for later heuristics throughout the file.

### Bit-field expansion subsystem

Key helpers:

- `narrow_bit_field_mem`
- `adjust_bit_field_mem_for_reg`
- `lowpart_bit_field_p`
- `strict_volatile_bitfield_p`
- `simple_mem_bitfield_p`
- `store_bit_field_using_insv`
- `store_bit_field_1`
- `store_integral_bit_field`
- `store_fixed_bit_field`
- `store_fixed_bit_field_1`
- `store_split_bit_field`
- `extract_bit_field_using_extv`
- `extract_bit_field_as_subreg`
- `extract_bit_field_1`
- `extract_integral_bit_field`
- `extract_fixed_bit_field`
- `extract_fixed_bit_field_1`
- `extract_split_bit_field`
- public entry points `store_bit_field`, `extract_bit_field`, `extract_low_bits`

This subsystem handles register, subreg, and memory operands; scalar and vector cases; reverse storage order; strict volatile semantics; and fixed versus polynomial sizes.

### Shift and rotate expansion

- `expand_shift_1`
- `expand_shift`
- `maybe_expand_shift`
- `expand_variable_shift`
- `expand_rotate_as_vec_perm`

These routines select between direct shift/rotate optabs, widening, libcall fallback, rotate decomposition into shifts plus `ior`/`plus`, repeated-add expansion for expensive constant left shifts, and vector permute expansion for byte-aligned vector rotates.

### Multiply and multiply-high subsystem

- `synth_mult`
  Recursive search for cheap multiply-by-constant algorithms using shift/add/sub/factor patterns and the cost tables from `expmed.h`.
- `choose_mult_variant`
  Compares direct synthesis, synthesis of `-val` plus negate, and synthesis of `val - 1` plus add.
- `expand_mult_const`
  Emits the chosen constant-multiply sequence and attaches `REG_EQUAL` notes.
- `expand_mult`
  Public multiply expander that chooses constant-specialized expansion or generic optab lowering.
- `choose_multiplier`
  Computes fixed-point reciprocals used by division-by-constant transforms.
- `invert_mod2n`
  Computes inverse modulo `2**n` for exact division transforms.
- `expand_mult_highpart_adjust`
- `extract_high_half`
- `expmed_mult_highpart_optab`
- `expmed_mult_highpart`

These routines form the backbone of constant multiply/divide optimization.

### Division/modulo subsystem

- `expand_smod_pow2`
- `expand_sdiv_pow2`
- `expand_divmod`

`expand_divmod` is the largest public decision engine in the file. It handles trunc/floor/ceil/exact/round division and remainder, signed and unsigned, constants and variables, and chooses between shifts, reciprocal multiply-high sequences, divmod instructions, quotient instructions plus multiply/subtract remainder formation, and libcalls.

### Comparison and store-flag subsystem

- `expand_and`
- `emit_cstore`
- `emit_store_flag_1`
- `emit_store_flag_int`
- `emit_store_flag`
- `emit_store_flag_force`
- `canonicalize_comparison`
- `do_cmp_and_jump`

These functions lower comparisons either to target `cstore` patterns or to synthesized arithmetic/branch sequences, with special handling for integer zero tests, equality transforms, floating-point ordered/unordered logic, and immediate canonicalization based on compare cost.

### Other helpers

- `negate_rtx`
- `flip_storage_order`
- `expand_inc`, `expand_dec`
- `make_tree`

`make_tree` is notable because it reconstructs tree expressions from selected RTL patterns, including constants, vectors, arithmetic, shifts, divs, extensions, and symbol references.

## Control Flow

### 1. Cost-model initialization

`init_expmed` builds representative RTL expressions, iterates over speed/size modes and machine modes, and fills `target_expmed` cost tables. It also clears or enables the multiply algorithm hash. Most later decisions read these cached costs through inline helpers from `expmed.h`.

### 2. Bit-field store path

`store_bit_field` is the public entry:

- first, it checks strict volatile handling and C++ bit-region restrictions
- then delegates to `store_bit_field_1`
- `store_bit_field_1` normalizes `SUBREG`s, handles vector `vec_set`, full-register subreg stores, simple aligned memory stores, and mode punning cases
- for integral fixed-size fields it calls `store_integral_bit_field`
- `store_integral_bit_field` tries:
  - `movstrict`
  - multiword chunking
  - register/memory insertion patterns (`insv`)
  - memory-to-register patching
  - fixed-mask/shift fallback via `store_fixed_bit_field`
- `store_fixed_bit_field` and `store_fixed_bit_field_1` implement the final mask/clear/or sequence
- split fields fall back to `store_split_bit_field`

### 3. Bit-field extract path

`extract_bit_field` is the public mirror:

- handles strict volatile full-width loads and narrowed-load cases first
- then uses `extract_bit_field_1`
- `extract_bit_field_1` tries vector extraction, subreg extraction, simple memory loads, non-integral mode punning, and then fixed-size integral extraction
- `extract_integral_bit_field` tries:
  - multiword chunking
  - register or memory `extv/extzv`
  - memory-to-register extraction
  - fixed shift/mask fallback
- final conversion goes through `convert_extracted_bit_field`

The overall design is "use the cheapest/most direct architectural form first, then degrade gracefully to generic RTL synthesis."

### 4. Shift/rotate path

`expand_shift_1` centralizes shift/rotate decisions:

- canonicalizes shift counts when the target truncates them
- rewrites some rotates by constant amount to the opposite direction
- special-cases 16-bit rotate-by-byte as byte-swap
- may replace constant left shifts with repeated adds when cost tables say that is cheaper
- tries direct optabs, widening, then libcall/widen fallbacks
- if rotate instructions are unavailable, decomposes rotate into two shifts plus `ior` or `plus`

Public wrappers differ only in whether the shift amount is constant, variable tree input, or failure-tolerant.

### 5. Constant multiply path

`expand_mult` routes constant operands into `choose_mult_variant` and `expand_mult_const`.

`synth_mult` recursively searches a space of transformations:

- strip low zero bits into shifts
- add/subtract one from odd constants
- factor through `2**m +/- 1`
- use shift-add/sub idioms

The search is pruned by `mult_cost` limits and cached in `alg_hash_entry`. `expand_mult_const` then emits the selected algorithm step-by-step and tries to preserve CSE opportunities with `REG_EQUAL` notes.

### 6. Divide/modulo path

`expand_divmod` first normalizes mode, target, volatility, and rounding mode requirements, then branches by operation kind:

- trunc division/modulo:
  - powers of two use shifts, masks, `expand_sdiv_pow2`, or `expand_smod_pow2`
  - non-powers-of-two constants use reciprocal multipliers from `choose_multiplier`
  - exact division uses `invert_mod2n` and multiply-by-inverse
  - otherwise it tries direct quotient/mod/divmod optabs or libcalls
- floor and ceil variants adjust truncating results based on sign/remainder
- round variants use quotient/remainder and half-divisor comparisons

If only quotient is available and remainder is needed, it reconstructs remainder as `op0 - quotient * op1`.

### 7. Compare/store-flag path

`emit_store_flag` first attempts non-branchy target `cstore` expansion through `emit_store_flag_1` and `emit_cstore`. If that fails, it explores integer- or float-specific arithmetic tricks, reverse comparisons, sign-bit tests, XOR/sub-to-zero rewrites, conditional moves, and finally `emit_store_flag_force` falls back to explicit compare/jump/set sequences.

`canonicalize_comparison` is a smaller but important control-flow component: it rewrites `>`/`>=`/`<`/`<=` against immediates by adjusting the constant by `+/-1` only when that reduces compare-immediate cost and does not overflow.

## Dependencies

`expmed.cc` depends on a large slice of GCC backend infrastructure:

- backend and target support:
  - `backend.h`
  - `target.h`
  - `tm_p.h`
  - `optabs.h`
  - `insn-codes.h` via `expmed.h`
- RTL and emit/manipulation support:
  - `rtl.h`
  - `emit-rtl.h`
  - `explow.h`
  - `expr.h`
  - `recog.h`
  - `dojump.h`
- tree/type support for `make_tree` and shift wrappers:
  - `tree.h`
  - `fold-const.h`
  - `stor-layout.h`
  - `langhooks.h`
  - `tree-vector-builder.h`
- diagnostics and profile hooks:
  - `diagnostic-core.h`
  - `predict.h`
- internal GCC utilities such as `wide_int`, `poly_int`, mode iterators, and target hooks

The file is tightly coupled to optab availability, machine modes, endianness macros, and target hooks such as `targetm.scalar_mode_supported_p`, `targetm.vector_mode_supported_p`, `targetm.modes_tieable_p`, `targetm.cstore_mode`, and jump/conditional-move generation hooks.

## Integration Points

- The header/API surface in `expmed.h` makes this file callable from other expansion and lowering code in GCC.
- The optab layer is a primary integration boundary: `expand_binop`, `expand_unop`, `expand_twoval_binop`, `optab_handler`, and `convert_optab_handler` determine when target machine descriptions provide direct support.
- Generated insn patterns integrate through `maybe_expand_insn` for insert/extract/vector ops and `cstore`.
- Comparison and branch support integrates through `do_compare_rtx_and_jump`, `emit_conditional_move`, and target jump generation.
- Cost modeling integrates with GCC's global optimization policy via `optimize_insn_for_speed_p()` and `set_src_cost`.
- Vector integration appears in `vec_set`, `vec_extract`, `vec_perm`, and vector-mode tieability logic.
- `make_tree` integrates back toward tree IR, which is unusual in this file and suggests reuse by loop or induction transformation code.

## Risks

- The file is highly mode-sensitive. Many paths assume precise relationships among `machine_mode`, `scalar_int_mode`, `word_mode`, endianness, and subreg legality; a target that violates assumptions can fail late or miscompile.
- There are many speculative expansion attempts guarded by `start_sequence`/`end_sequence` or `delete_insns_since`. Missing cleanup around failed attempts would leak incorrect RTL, so these rollback points are critical.
- Constant-division transforms depend on subtle arithmetic proofs around reciprocals, sign adjustment, and power-of-two special cases. This area is historically high-risk for edge-case miscompiles.
- Bit-field code must reconcile ABI layout, volatile semantics, memory model restrictions, subreg validity, and reverse storage order. That combination is intrinsically brittle.
- `reverse storage order` support is partial and explicitly guarded by `sorry(...)` diagnostics for unsupported target layouts.
- The multiply synthesis cache is heuristic and direct-mapped. It improves compile-time and code quality on average but can vary behavior based on collisions and optimization mode.
- Some paths issue user-visible diagnostics, such as warnings for truncated out-of-bounds bit-field writes, which means frontend-visible behavior can depend on backend expansion feasibility.

## Test/Build Signals

- Build-time signals:
  - the file requires generated instruction metadata and a fully configured GCC backend build environment
  - successful compilation depends on many target hooks, optabs, and mode iterators being available
- Internal correctness signals in the code:
  - extensive `gcc_assert` and `gcc_unreachable` checks
  - rollback of failed speculative expansion with `delete_insns_since`
  - `sorry(...)` diagnostics when reverse storage order cannot be supported
  - a `warning(...)` for truncated out-of-bounds bit-field writes
- Code-generation signals implied by the file:
  - regression tests for volatile and non-volatile bit-fields
  - endianness-sensitive bit-field extraction/store tests
  - tests for constant multiply/divide and exact division optimization
  - compare/store-flag lowering tests, especially zero tests and floating-point ordered/unordered cases
  - vector extract/set/permute-based rotate tests
  - multiword integer and high-part multiplication tests

Within the file itself, the strongest indication of expected validation style is that many comments reference tricky historical correctness cases and rollback behavior, so the practical test surface is broad backend RTL-expansion regression coverage rather than unit-style local testing.
