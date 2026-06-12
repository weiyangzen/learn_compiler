# Research: sources/gcc/libgcc/config/libbid/bid64_fma.c

## Purpose
This file implements fused multiply-add for BID64, computing `x * y + z` with one final rounding step and the required IEEE special-case behavior.

## Important APIs/Data Structures
- `bid64_fma(UINT64 x, UINT64 y, UINT64 z, ...)`: fused multiply-add entry point.
- External dependency `bid64_mul`: reused when the addend is zero or when the product path can be delegated.
- Inline-add helpers from `bid_inline_add.h`: `get_add64`, `get_add128`, `add_zero64`, `BID_normalize`, `__bid_full_round64_remainder`.
- `unpack_BID64`: decodes all three operands.
- `UINT128 P`, `PU`, `CT`, `CZ`: product, rounding, and aligned-addend temporaries.
- Shared tables: `estimate_decimal_digits`, `power10_table_128`, `round_const_table`.

## Control Flow
The function unpacks all operands and resolves NaNs before anything else, quieting signaling NaNs and setting invalid when required. It then handles infinities and zeros with full fused semantics: `inf * 0` is invalid, an infinite product combined with opposite-signed infinity is invalid, and zero multiplicands can reduce the operation to a rounded add-with-zero path via `add_zero64`.

For finite nontrivial inputs, the algorithm estimates whether the product coefficient is short enough to fit the exact 64-bit fast path. If so, it computes the product coefficient directly and either calls `get_add64` or, when the final exponent is already problematic, drops into the broader alignment path. If the product is larger and `z` is zero, it simply delegates to `bid64_mul`.

The general path forms the full 128-bit product, estimates its decimal digit count, determines how many digits must eventually be rounded away, and aligns `z` to the product’s scale. When underflow is possible, the code may renormalize around the addend, compute the combined coefficient in extended precision, and finish with `__bid_full_round64_remainder`. Otherwise it uses `get_add128` for cases with truncated product digits or `get_add64` when the product fits after all. The file preserves one-rounding FMA semantics by postponing final packing until after the multiply and add have been combined in aligned integer space.

## Dependencies
- `bid_inline_add.h` rather than only `bid_internal.h`, because the implementation relies on shared inline helpers for aligned add/normalize/round logic.
- `bid64_mul` from the multiplication unit for degenerate or delegated paths.
- Shared power-of-ten tables, digit-estimation tables, and exception flag support.
- 64x64 and 128-bit arithmetic helpers from the BID support layer.

## Integration Points
This file sits between the standalone multiply and add implementations. It reuses `bid64_mul` when profitable and uses the shared inline-add helpers so its rounding logic stays consistent with ordinary BID64 addition. Any caller expecting fused semantics should reach this file rather than composing `bid64_mul` and `bid64_add` separately.

## Risks
- Correct fused behavior depends on delaying rounding until after the add; accidental reuse of pre-rounded intermediate results would break the contract.
- The special-case lattice for NaNs, infinities, and zero multiplicands is dense and easy to regress.
- Underflow handling includes sign-sensitive remainder logic and multiple normalization exits, which are high-risk branches.

## Test/Build Signals
- The file’s only include is `bid_inline_add.h`, signaling that much of its correctness depends on shared inline helper behavior as well as this translation unit.
- Tests should compare fused results against separate multiply-plus-add to confirm the expected differences on half-way and cancellation cases.
- Edge coverage should include `inf*0+z`, opposite-signed infinite cancellation, zero addends, and subnormal/underflow-adjacent products.
