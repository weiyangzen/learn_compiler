## `sources/llvm-project/clang/test/Frontend/fixed_point_add.c`
- Purpose: IR regression test for fixed-point `+` across signed/unsigned `_Accum`/`_Fract`, integer/bool mixing, and saturated destinations.
- Important symbols: global operands (`sa`, `a`, `usa`, `sf`, `uf`, `sa_sat`, `usa_sat`, `uf_sat`, `i`, `ui`, `b`) plus many tiny functions named by operand/result shape like `sadd_sasaf`, `int_aab`, `sat_usasusasi`.
- Dependencies/config: two `clang_cc1` modes, plain `-ffixed-point` and `-fpadding-on-unsigned-fixed-point`; checked with `FileCheck` under `SIGNED` vs `UNSIGNED` prefixes. Saturating paths depend on LLVM intrinsics such as `llvm.sadd.sat.*` and `llvm.uadd.sat.*`.
- Integration role: exercises Clang’s common-type selection, sign/zero extension, scale alignment via shifts, truncation/downscaling, and special handling for padded unsigned fixed-point layouts.
- Risks: many expectations hinge on exact temporary widths (`i17`, `i39`, `i41`, etc.) and chosen arithmetic right/left shifts; backend or semantic refactors can break tests by changing legalization strategy even if language semantics stay valid.
- Study notes: compare `sa + usa`, `usa + i`, and saturated unsigned cases to see how padding changes both the arithmetic width and whether signed or unsigned saturation intrinsics are selected.

## `sources/llvm-project/clang/test/Frontend/fixed_point_add_const.c`
- Purpose: constant-folding coverage for fixed-point addition at global initialization time.
- Important symbols: globals like `sa_const`, `a_const`, `usa_const2`, `lf_const`, and saturated globals `sat_sa_const*`, `sat_usa_const*`.
- Dependencies/config: same two frontend modes as above; validation is only on emitted global initializers, not function IR.
- Integration role: checks compile-time evaluation for mixed fixed-point types, signed/unsigned combinations, integer operands, negatives, and saturated results.
- Risks: expected constants differ under padded unsigned mode, so any change in unsigned fractional-bit policy will ripple through many literal values.
- Study notes: good file for learning encoded storage values: e.g. same mathematical result can produce different unsigned encodings under `SIGNED` vs `UNSIGNED` check prefixes.

## `sources/llvm-project/clang/test/Frontend/fixed_point_as_variables.c`
- Purpose: parser/semantic check that `_Accum` is only treated as the fixed-point keyword when fixed-point support is enabled.
- Important symbols: `int _Accum;` plus `#ifdef FIXED_POINT` expected diagnostics.
- Dependencies/config: one run without `-ffixed-point`, one with it and `-DFIXED_POINT=1`; uses `-verify`.
- Integration role: guards the tokenization/specifier path so `_Accum` can still behave like an identifier in non-fixed-point mode, but conflicts as a type-specifier when enabled.
- Risks: this is a very syntax-sensitive test; diagnostic wording and source location must stay stable.
- Study notes: useful minimal example of feature-gated keyword behavior.

## `sources/llvm-project/clang/test/Frontend/fixed_point_bit_widths.c`
- Purpose: ABI-facing size/alignment test for all primary, aliased, and saturated fixed-point types.
- Important symbols: `size_*` and `align_*` globals for signed/unsigned `_Accum` and `_Fract` families, with and without `_Sat`.
- Dependencies/config: `clang -S -emit-llvm` across several targets (`x86_64`, PS4 triple, `ppc64`), checked via emitted integer constants.
- Integration role: locks down storage width and alignment assumptions that later IR tests depend on.
- Risks: any target-specific ABI change, or a frontend decision to vary widths by target, will invalidate large blocks of expectations.
- Study notes: visible mapping is 2/4/8 bytes for `_Accum` and 1/2/4 bytes for `_Fract`; `_Sat` does not change size/alignment here.

## `sources/llvm-project/clang/test/Frontend/fixed_point_comparisons.c`
- Purpose: verifies lowering of fixed-point comparisons, both constant-folded globals and runtime `icmp` generation.
- Important symbols: many `_Bool` globals for folded results, plus functions `TestComparisons`, `TestIntComparisons`, `TestComparisonSignage`, `TestSaturationComparisons`, `StoreBooleanResult`.
- Dependencies/config: runs in normal and padded-unsigned modes, and repeats both with `-fexperimental-new-constant-interpreter`.
- Integration role: checks operand normalization before comparison, signed vs unsigned predicate choice (`sgt` vs `ugt` etc.), int promotions, enum/bool handling, and boolean result materialization back into `int`.
- Risks: this file is sensitive to exact conversion width choice and to constant interpreter/frontend parity; it also encodes a visible mode-dependent equality outcome for `2.6hk` vs `2.6uhk`.
- Study notes: the runtime checks are valuable because they show comparison lowering directly, without arithmetic write-back noise.

## `sources/llvm-project/clang/test/Frontend/fixed_point_compound.c`
- Purpose: broad IR coverage for compound assignments on fixed-point types: `+=`, `-=`, `*=`, `/=`, and shifts, including float interop and saturation.
- Important symbols: globals for signed/unsigned fixed-point values, saturated variants, integers, `signed char c`, and `float fl`; functions like `add_auf`, `mul_csa`, `div_afl`, `shft_sufi`.
- Dependencies/config: two frontend modes; heavy dependence on LLVM fixed-point intrinsics such as `smul.fix`, `sdiv.fix`, `sshl.sat`, plus FP conversion intrinsics like `llvm.fptosi.sat`.
- Integration role: validates read-modify-write semantics where result type is the LHS type, including rescaling before storing back into narrower or differently signed operands.
- Risks: extremely implementation-shaped; exact extension widths, intermediate signedness, and rounding/truncation sequences are part of the expected contract here.
- Study notes: compare `a += fl` versus `fl += a` to see asymmetric conversion direction; compare `c += a` and `c += sa` for integer destination rounding behavior.

## `sources/llvm-project/clang/test/Frontend/fixed_point_conversions.c`
- Purpose: comprehensive runtime conversion test among fixed-point types, integers, `float`/`double`, and saturated forms, in both C and C++ modes.
- Important symbols: global inventories for all core types plus functions grouped by theme: `fix_same*`, `fix_cast*`, `fix_sign*`, `fix_sat*`, `fix_fract*`, `fix_int*`, `int_fix*`, `float_fix*`, `fix_float*`, `float_sat*`.
- Dependencies/config: runs under `clang_cc1` as C and C++, with/without padded unsigned mode; relies on many LLVM saturation intrinsics.
- Integration role: central semantic matrix for assignment/cast lowering, especially sign changes, scale changes, and saturating clamps after conversion.
- Risks: very broad blast radius; any shift in conversion policy, rounding, or unsigned padding semantics will fail many unrelated-looking checks.
- Study notes: `fix_sign*` and `fix_sat5/6/10` are the clearest places to study how padded unsigned formats alter scale and min/max clamping.

## `sources/llvm-project/clang/test/Frontend/fixed_point_conversions_const.c`
- Purpose: compile-time constant conversion coverage across fixed-point, integer, and floating-point domains.
- Important symbols: globals encoding direct conversions, overflow-allowed cases, and saturating constants such as `sat_sa_const*`, `sat_usa_const*`.
- Dependencies/config: normal/padded unsigned runs, each repeated with the experimental constant interpreter.
- Integration role: ensures constant evaluator matches runtime conversion rules, including literal scaling, truncation, sign conversion, saturation, and acceptance of undefined-but-allowed overflow initializers.
- Risks: some declarations intentionally rely on overflow behavior being accepted, so diagnostics policy changes could alter the test’s role.
- Study notes: good companion to `fixed_point_conversions.c`; this file shows stored constants only, making scale factors easier to reverse-engineer.

## `sources/llvm-project/clang/test/Frontend/fixed_point_conversions_half.c`
- Purpose: `_Float16`-specific conversion and saturation coverage on `arm64`.
- Important symbols: half global `h`, fixed-point globals and saturated counterparts, functions `half_fix*`, `half_sat*`, `fix_half*`.
- Dependencies/config: `arm64-unknown-linux-gnu` target, with/without padded unsigned mode. Some paths extend half to float before scaling for wider destinations.
- Integration role: checks frontend support for half-precision interop, including when conversion is done directly in `half` and when widened to `float` first.
- Risks: target- and type-specific lowering details matter here; optimizer/legalizer changes around `half` arithmetic could perturb exact IR.
- Study notes: narrow destinations (`sf`, `sa`) stay in `half`; wider ones (`lf`, `la`, `ula`) visibly go through `fpext` to `float`.

## `sources/llvm-project/clang/test/Frontend/fixed_point_crash.c`
- Purpose: regression test for prior crash scenarios involving unions and comma operators with fixed-point expressions.
- Important symbols: `union a { _Accum x; int i; }`, functions `fn1`, `fn2`, and global initializer `acc`.
- Dependencies/config: `-verify`, repeated with the experimental constant interpreter.
- Integration role: ensures sema/constant-eval paths survive union member writes and comma-expression handling, while still emitting expected warnings.
- Risks: intentionally minimal; any warning wording or constant-expression rules around comma operators could require updates.
- Study notes: this is about frontend robustness more than fixed-point arithmetic correctness.

## `sources/llvm-project/clang/test/Frontend/fixed_point_declarations.c`
- Purpose: declaration and literal smoke test for all fixed-point families and representative boundary literals.
- Important symbols: global declarations for primary/aliased/saturated types, plus literal-initialized globals for ordinary values, maxima, one-equivalent `_Fract` values, epsilon, zero, and hex-exponent edge cases (`e1`..`E8`).
- Dependencies/config: single `clang -ffixed-point -S -emit-llvm` run against `x86_64-linux`.
- Integration role: locks down parsing, default zero initialization, and literal encoding rules in emitted globals.
- Risks: literal parser behavior is heavily baked in here, including acceptance of `_Fract` values written as exactly `1.0` mapping to max representable value.
- Study notes: one of the best files for understanding suffix vocabulary (`hk`, `uk`, `uhr`, etc.) and stored bit patterns for edge literals.

## `sources/llvm-project/clang/test/Frontend/fixed_point_div.c`
- Purpose: IR regression test for fixed-point division across type families, integer/bool mixes, and saturated destinations.
- Important symbols: same operand inventory style as add/mul; functions like `sdiv_sasaf`, `udiv_uausaua`, `int_aia`, `sat_uasuausas`.
- Dependencies/config: normal vs padded unsigned modes; relies on `llvm.sdiv.fix.*`, `llvm.udiv.fix.*`, and saturating variants.
- Integration role: checks common-type computation for division, correct signed/unsigned intrinsic selection, and scale parameter selection passed into the intrinsic.
- Risks: division lowering is especially brittle because both the promoted width and fractional-bit count argument are asserted.
- Study notes: compare `usa / i` and `ui / usa`; the former tests fixed-point numerator, the latter integer numerator scaled into fixed-point before division.

## `sources/llvm-project/clang/test/Frontend/fixed_point_div_const.c`
- Purpose: compile-time constant folding for division, including many overflow/saturation edge cases.
- Important symbols: `sa_const*`, `usa_const*`, `lf_const`, and a dense set of saturated globals `sat_sa_const*`, `sat_usa_const*`.
- Dependencies/config: normal/padded unsigned runs, repeated with experimental constant interpreter.
- Integration role: validates constant evaluator semantics for scale-sensitive division, sign behavior, and saturated clamping at both positive and negative extremes.
- Risks: division rounding near representational limits is subtle; cases like tiny negatives and exact max/min quotients are intentionally sharp.
- Study notes: the “Some more cases” block is the most valuable part; it probes overflow boundaries and single-step representable results.

## `sources/llvm-project/clang/test/Frontend/fixed_point_errors.c`
- Purpose: negative test suite for invalid types, bad specifier combinations, invalid literals/suffixes, overflow diagnostics, shift diagnostics, and division-by-zero constant evaluation.
- Important symbols: many intentionally invalid declarations and globals; `CheckSuffixOnIntegerLiterals` concentrates integer-literal suffix failures.
- Dependencies/config: `-verify`, repeated with experimental constant interpreter.
- Integration role: defines the diagnostic surface for unsupported forms such as `long long _Accum`, `_Complex _Fract`, `_Sat` on non-fixed-point types, invalid suffix spelling, and overflow warnings for non-saturating expressions.
- Risks: very diagnostic-string-sensitive; changes in parser recovery or warning categorization can cause widespread churn.
- Study notes: this file doubles as a compact spec of what Clang currently rejects or only warns about, including the distinction between hard literal-fit errors and softer implicit-conversion overflow warnings.

## `sources/llvm-project/clang/test/Frontend/fixed_point_errors.cpp`
- Purpose: C++-mode negative coverage for fixed-point availability and literal/type errors.
- Important symbols: `#ifdef WITHOUT_FIXED_POINT` branches, bad integer-suffix uses, and a bad pointer initialization from `10.0k`.
- Dependencies/config: two runs, one plain C++ with `-DWITHOUT_FIXED_POINT`, one with `-ffixed-point`.
- Integration role: confirms C++ mode follows the same feature gating and basic typing rules as C, while also checking ordinary C++ initialization diagnostics.
- Risks: limited coverage, but still sensitive to parser wording around unknown type names and literal suffix recognition.
- Study notes: useful to contrast with `fixed_point_not_enabled.c`; this is the C++ analogue.

## `sources/llvm-project/clang/test/Frontend/fixed_point_mul.c`
- Purpose: IR regression test for fixed-point multiplication across signed/unsigned, integer/bool operands, and saturated forms.
- Important symbols: same structure as add/div files; functions like `smul_asaua`, `umul_usausauf`, `int_usauiusa`, `sat_usasusasi`.
- Dependencies/config: normal/padded unsigned modes; depends on `llvm.smul.fix.*`, `llvm.umul.fix.*`, and saturating variants.
- Integration role: verifies operand promotion, scale propagation into multiplication intrinsics, and correct store-back conversion for result types.
- Risks: padded unsigned mode changes both intrinsic family and scale constant, so these checks are coupled tightly to representation policy.
- Study notes: compare `sa * usa` with `usa * usa`; the first still uses signed multiply in common promoted type, while pure unsigned cases switch to unsigned intrinsics in `SIGNED` mode.

## `sources/llvm-project/clang/test/Frontend/fixed_point_mul_const.c`
- Purpose: compile-time folding test for multiplication, including mixed kinds and saturation.
- Important symbols: `sa_const*`, `usa_const*`, `lf_const`, and saturated globals.
- Dependencies/config: normal vs padded unsigned runs; values are checked as global initializers.
- Integration role: ensures constant evaluator matches runtime multiply semantics for mixed-scale operands, integer multiplication, negatives, and saturating overflow.
- Risks: mode-dependent unsigned encodings again make this sensitive to policy changes around unsigned fractional bits.
- Study notes: a compact file for learning how multiplication scales encoded values upward and then rescales into the destination type.

## `sources/llvm-project/clang/test/Frontend/fixed_point_not_enabled.c`
- Purpose: verifies that fixed-point keywords and suffixes are rejected when `-ffixed-point` is absent.
- Important symbols: invalid declarations using `_Accum`, `_Fract`, `_Sat`, and bad literals `10k`, `10r`, `10.0k`, `10.0r`.
- Dependencies/config: single `clang_cc1 -verify` run without the feature flag.
- Integration role: protects feature gating and fallback parsing behavior in C mode.
- Risks: parser recovery around `_Sat _Accum` is asserted via two diagnostics on one declaration, so wording/order changes matter.
- Study notes: pairs naturally with `fixed_point_as_variables.c` and `fixed_point_errors.cpp`.

## `sources/llvm-project/clang/test/Frontend/fixed_point_same_fbits.c`
- Purpose: checks alternate unsigned fixed-point encoding where unsigned types use the same fractional-bit count as signed types.
- Important symbols: local unsigned `_Accum`/`_Fract` variables initialized to `0.5...` literals.
- Dependencies/config: default `clang -ffixed-point` run vs a second `clang_cc1 -ffixed-point -fpadding-on-unsigned-fixed-point` run, checked under `DEFAULT` and `SAME`.
- Integration role: captures representation-policy differences in stored constants for unsigned fixed-point types.
- Risks: the comment mentions `-fsame-fbits` while the visible run line uses `-fpadding-on-unsigned-fixed-point`; that visible naming mismatch could confuse future maintainers.
- Study notes: this is the smallest file showing how one math value (`0.5`) maps to different stored integers under the two unsigned layouts.

## `sources/llvm-project/clang/test/Frontend/fixed_point_shift.c`
- Purpose: IR regression coverage for left/right shifts on signed, unsigned, and saturated fixed-point values.
- Important symbols: signed/unsigned `_Accum` and `_Fract` globals, saturated variants, and functions grouped as `sleft_*`, `uleft_*`, `sright_*`, `uright_*`, `satleft_*`.
- Dependencies/config: normal vs padded unsigned modes; saturation uses `llvm.sshl.sat.*` or `llvm.ushl.sat.*`.
- Integration role: checks that shifts are treated largely as raw integer bit shifts on storage values, with signedness deciding `ashr` vs `lshr`, and saturation only on left shifts for `_Sat` types.
- Risks: exact truncation of shift counts to operand width is asserted for narrow types; backend canonicalization could alter shape.
- Study notes: this file is intentionally low-level: unlike arithmetic ops, no scale alignment happens before shifting.

## `sources/llvm-project/clang/test/Frontend/fixed_point_shift_const.c`
- Purpose: constant-folding test for shift expressions on fixed-point values, including saturated left shifts.
- Important symbols: globals `sa_const*`, `f_const*`, `uf_const*`, `ssa_const*`, `ssf_const1`, `suf_const*`, `sua_const2`.
- Dependencies/config: normal vs padded unsigned runs; checks only final stored constants.
- Integration role: validates compile-time shift semantics, including arithmetic right shift of negative fixed-point values and saturating left-shift clamping.
- Risks: edge cases around negative values and padded unsigned saturation are particularly policy-sensitive.
- Study notes: good follow-up to `fixed_point_shift.c` because it shows final encoded outcomes without the intermediate IR noise.
