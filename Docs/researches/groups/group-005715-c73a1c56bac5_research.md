## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/non-overloaded/xsfvcp-xvw.c`
Purpose: exhaustive CodeGen coverage for non-overloaded SiFive `xsfvcp` widening-convert intrinsics in the `vvw`, `xvw`, `ivw`, and `fvw` families, with and without `_se`, across RV32 and RV64.

Important symbols/configuration:
- `#include <sifive_vector.h>` supplies the builtin wrappers and RVV typedefs.
- `p27_26` and `p26` encode immediate control bits passed as the first intrinsic operand; `simm5` exercises signed-immediate forms.
- `RUN` lines enable `+v`, `+zfh`, `+xsfvcp`; both `riscv32` and `riscv64` are checked.
- FileCheck patterns verify exact lowering to `llvm.riscv.sf.vc.*` intrinsics, including scalar-width differences (`i32` vs `i64` VL/control operands).

Dependencies/integration role:
- Depends on Clang’s RISCV builtin mapping, LLVM intrinsic selection, RVV scalable vector typing, and the SiFive vendor extension header.
- Acts as a broad ABI/codegen contract for many operand shapes: vector-vector, vector-scalar integer, vector-immediate, and vector-floating forms.

Risks:
- High duplication means easy drift between wrapper names, LMUL/SEW pairings, and expected IR mangling.
- The control-bit immediates are semantically opaque here; failures may be hard to localize without the header or backend definitions.
- `_se` vs non-`_se` variants differ only in intrinsic spelling, so accidental aliasing/regressions are plausible.

Study notes:
- The pattern is systematic: wrapper suffixes encode source/destination widths and LMUL scaling; expected IR names mirror that encoding.
- `vvw` widens from vector/vector inputs, `xvw` from vector/scalar integer, `ivw` from vector/immediate, `fvw` from vector/fp scalar.
- `_se` variants map to distinct LLVM intrinsics, not just flags on the same intrinsic.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_x_f_qf.c`
Purpose: tests overloaded non-policy signed float-to-int narrowing clip wrappers for `xsfvfnrclipxfqf`.

Important symbols/configuration:
- `RUN` enables `+v` and `+xsfvfnrclipxfqf` on `riscv64`.
- Calls to `__riscv_sf_vfnrclip_x_f_qf(...)` are overloaded by vector type and mask presence.
- Unmasked forms check lowering to `llvm.riscv.sf.vfnrclip.x.f.qf.*` with rounding-mode immediate `i64 7`.
- Masked forms check `.mask` intrinsics and policy immediate `i64 3`.

Dependencies/integration role:
- Verifies header-side C overloading resolves to the correct builtin and LMUL-specific intrinsic signature.
- Ensures mask types (`vbool64_t` ... `vbool4_t`) line up with result vector types.

Risks:
- Overload resolution bugs would silently select wrong element widths or mask shapes.
- The default RM value `7` is implicit API behavior; if the header changes, this file catches it.

Study notes:
- Result types are `vint8*`; sources are `vfloat32*`, so this specifically exercises quad-float narrowing to 8-bit signed outputs.
- `poison` maskedoff in checks indicates non-policy unmasked wrappers do not preserve old destination values.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_x_f_qf_rm.c`
Purpose: same intrinsic family as above, but explicitly tests overloaded APIs that take a rounding-mode argument.

Important symbols/configuration:
- Every wrapper passes literal `2` as the RM and FileCheck expects `i64 2`.
- Masked variants still use policy immediate `i64 3`.

Dependencies/integration role:
- Confirms explicit-RM overloads bypass the default `7` behavior and preserve the same vector/mask typing.

Risks:
- Easy place for argument-order bugs: `rs1`, `rm`, and `vl` are all scalar operands.
- If the header accidentally routes explicit-RM calls to default-RM builtins, only this file should fail.

Study notes:
- Compare directly with the non-`_rm` file: only the RM immediate changes.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_xu_f_qf.c`
Purpose: overloaded non-policy coverage for unsigned float-to-int narrowing clip wrappers.

Important symbols/configuration:
- Uses `__riscv_sf_vfnrclip_xu_f_qf(...)`.
- Checks `llvm.riscv.sf.vfnrclip.xu.f.qf.*` and `.mask.*`.
- Default RM is again `7`; masked policy immediate is `3`.

Dependencies/integration role:
- Mirrors the signed file but validates unsigned result typing (`vuint8*`) and intrinsic namespace `xu`.

Risks:
- Signed/unsigned confusion in header generation or backend naming would surface here.
- Because signatures otherwise mirror the signed variant, copy/paste mistakes are a realistic failure mode.

Study notes:
- Useful paired reading with the signed file to isolate the effect of signedness on naming and types.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfnrclip_xu_f_qf_rm.c`
Purpose: explicit-rounding-mode version of the unsigned overloaded narrowing-clip tests.

Important symbols/configuration:
- Literal RM `2` is threaded into every expected intrinsic call.
- Masked variants still encode non-policy mask behavior with trailing immediate `3`.

Dependencies/integration role:
- Completes the overloaded API matrix: signed/unsigned and implicit/explicit RM.

Risks:
- Same scalar-argument ordering hazard as the signed `_rm` file.
- Because all functions are near-identical structurally, maintenance errors can hide until backend renaming or header regeneration.

Study notes:
- Best read as a delta against the previous file: only RM handling differs.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vfwmacc_4x4x4.c`
Purpose: tests overloaded non-policy widening BF16 multiply-accumulate wrappers for the `xsfvfwmaccqqq` extension.

Important symbols/configuration:
- `RUN` enables `+zvfbfmin` and `+xsfvfwmaccqqq`.
- Wrapper `__riscv_sf_vfwmacc_4x4x4(...)` lowers to `llvm.riscv.sf.vfwmacc.4x4x4.*`.
- FileCheck expects trailing immediate `i64 3`, indicating non-policy behavior.

Dependencies/integration role:
- Validates BF16 vector type plumbing from `sifive_vector.h` through Clang and LLVM.
- Covers LMUL scaling between BF16 inputs and widened `f32` accumulators.

Risks:
- BF16 support depends on both target feature gating and correct typedef mapping; failures may look like type mismatches rather than intrinsic mismatches.
- The asymmetric operand shapes (`vs1` fixed at `vbfloat16m1_t`, varying `vs2`) are easy to misread.

Study notes:
- This file checks a specialized tensor-like shape intrinsic rather than generic RVV arithmetic.
- The suffix `4x4x4` is reflected in operand vector widths, not just naming.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmacc_2x8x2.c`
Purpose: overloaded non-policy tests for signed quad multiply-accumulate shape `2x8x2`.

Important symbols/configuration:
- Requires `+xsfvqmaccdod`.
- `__riscv_sf_vqmacc_2x8x2(...)` lowers to `llvm.riscv.sf.vqmacc.2x8x2.*` with trailing policy immediate `3`.

Dependencies/integration role:
- Checks overloaded mapping from `vint8*` operands into widened `vint32*` accumulation results.

Risks:
- Operand width scaling is nontrivial: a fixed `vint8m1_t vs1` combines with varying `vs2` LMUL to produce varying `vint32` LMUL outputs.
- Extension-specific intrinsic names (`dod`) are only visible in target features, so backend/header mismatches can be subtle.

Study notes:
- This and the `4x8x4` file form a matched pair for two tensor shapes.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmacc_4x8x4.c`
Purpose: overloaded non-policy signed quad multiply-accumulate coverage for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Lowers to `llvm.riscv.sf.vqmacc.4x8x4.*`; expected policy immediate is `3`.

Dependencies/integration role:
- Similar to the previous file, but tests a different fixed-width operand pattern and corresponding intrinsic namespace.

Risks:
- The smaller `vs2` LMUL at low output widths (`vint8mf2_t`) makes type-ratio bugs likely.
- Because naming is close to `2x8x2`, extension dispatch errors are possible.

Study notes:
- Compare result/operand LMUL progression against `2x8x2`; the scaling differs even though the API pattern is identical.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccsu_2x8x2.c`
Purpose: overloaded non-policy mixed signed/unsigned quad MAC tests (`signed vs1`, `unsigned vs2`) for shape `2x8x2`.

Important symbols/configuration:
- Uses `__riscv_sf_vqmaccsu_2x8x2(...)`.
- Checks `llvm.riscv.sf.vqmaccsu.2x8x2.*` with policy immediate `3`.

Dependencies/integration role:
- Verifies signedness-sensitive overload selection in addition to width/LMUL matching.

Risks:
- Signedness bugs are easy to miss in IR because both operands are still `i8` vectors; only intrinsic name and C types distinguish them.

Study notes:
- The `su` suffix is the only visible signedness clue in lowered IR.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccsu_4x8x4.c`
Purpose: mixed signed/unsigned overloaded quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccsu.4x8x4.*`, policy immediate `3`.

Dependencies/integration role:
- Extends the `su` signedness matrix to the alternate tensor shape.

Risks:
- Same signedness ambiguity as above, plus possible confusion with `qmqaccu`/`qmqaccus` siblings.

Study notes:
- Read alongside the pure-signed and pure-unsigned `4x8x4` files to isolate signedness-only differences.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccu_2x8x2.c`
Purpose: overloaded non-policy unsigned/unsigned quad MAC coverage for shape `2x8x2`.

Important symbols/configuration:
- Uses `__riscv_sf_vqmaccu_2x8x2(...)`.
- Checks `llvm.riscv.sf.vqmaccu.2x8x2.*` with trailing `3`.

Dependencies/integration role:
- Ensures unsigned input vector typedefs still lower to the correct intrinsic despite identical IR element bitwidths.

Risks:
- Same “all operands are `i8` in IR” ambiguity; only intrinsic symbol spelling differentiates semantics.

Study notes:
- Good contrast case for `sf_vqmaccsu_*` and `sf_vqmaccus_*`.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccu_4x8x4.c`
Purpose: unsigned/unsigned overloaded quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Verifies `llvm.riscv.sf.vqmaccu.4x8x4.*`, policy immediate `3`.

Dependencies/integration role:
- Completes the non-policy overloaded `vqmacc*` signedness/shape matrix.

Risks:
- Near-duplicate structure makes regeneration and review error-prone.

Study notes:
- The file is mostly a type-dispatch regression test, not a semantic execution test.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccus_2x8x2.c`
Purpose: overloaded non-policy mixed unsigned/signed quad MAC tests (`unsigned vs1`, `signed vs2`) for shape `2x8x2`.

Important symbols/configuration:
- Uses `__riscv_sf_vqmaccus_2x8x2(...)`.
- Expected intrinsic family is `llvm.riscv.sf.vqmaccus.2x8x2.*`, policy `3`.

Dependencies/integration role:
- Covers the opposite signedness polarity from `su`.

Risks:
- `su` vs `us` confusion is a classic generator/header risk; IR integer types alone do not disambiguate it.

Study notes:
- This file exists mainly to pin the header’s naming and overload routing.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/non-policy/overloaded/sf_vqmaccus_4x8x4.c`
Purpose: overloaded non-policy mixed unsigned/signed quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccus.4x8x4.*` with trailing `3`.

Dependencies/integration role:
- Final piece of the non-policy overloaded `vqmacc*` matrix.

Risks:
- Same signedness-symbol ambiguity and copy/paste maintenance burden as sibling files.

Study notes:
- Compare only the intrinsic stem (`vqmacc`, `vqmaccu`, `vqmaccsu`, `vqmaccus`) across the family; the rest of the pattern is stable.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_x_f_qf.c`
Purpose: policy-aware, non-overloaded signed narrowing-clip tests covering tail/mask policy suffixes.

Important symbols/configuration:
- Wrappers are explicit, e.g. `_tu`, `_tum`, `_tumu`, `_mu`.
- Unmasked `_tu` forms pass `maskedoff` through as the first intrinsic operand.
- Masked variants lower to `.mask` intrinsics with policy immediates:
  - `2` for `_tum`
  - `0` for `_tumu`
  - `1` for `_mu`
- Default RM remains `7`.

Dependencies/integration role:
- Validates policy suffix decoding in Clang’s builtin layer, not just type dispatch.

Risks:
- Policy bugs are easy to introduce because only the trailing immediate changes while signatures remain nearly identical.
- Non-overloaded APIs are verbose and generator-dependent.

Study notes:
- This file is the clearest place to learn the policy-immediate encoding for this intrinsic family.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_x_f_qf_rm.c`
Purpose: same policy matrix as above, but with explicit rounding-mode arguments.

Important symbols/configuration:
- `_rm_*` wrappers pass RM literal `2`.
- Policy immediates remain `2`, `0`, `1` for `_tum`, `_tumu`, `_mu`.

Dependencies/integration role:
- Separates RM handling from policy handling and ensures both scalar control channels reach LLVM intact.

Risks:
- Highest scalar-operand density in this subset: maskedoff, `rs1`, `rm`, `vl`, and sometimes mask, so argument-order regressions are plausible.

Study notes:
- Compare against the previous file to understand which immediate encodes RM and which encodes policy.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_xu_f_qf.c`
Purpose: policy-aware non-overloaded coverage for unsigned narrowing-clip wrappers with default RM.

Important symbols/configuration:
- Uses explicit wrapper names like `__riscv_sf_vfnrclip_xu_f_qf_u8mf8_tu`.
- Checks `llvm.riscv.sf.vfnrclip.xu.f.qf.*`; policy immediate mapping matches the signed file.
- Default RM is `7`.

Dependencies/integration role:
- Confirms unsigned policy wrappers map to the unsigned intrinsic namespace while preserving policy semantics.

Risks:
- Same policy-immediate brittleness as the signed file, plus signed/unsigned namespace mixups.

Study notes:
- The policy behavior is identical to signed narrowing clip; only result signedness and intrinsic stem differ.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfnrclip_xu_f_qf_rm.c`
Purpose: unsigned policy-aware narrowing-clip tests with explicit RM.

Important symbols/configuration:
- `_rm_*` wrappers route RM literal `2`.
- Checks `.mask` variants with policy immediates `2`, `0`, `1`.

Dependencies/integration role:
- Completes the signed/unsigned x policy/RM matrix for `vfnrclip`.

Risks:
- Very generator-heavy; subtle renaming errors could survive casual review.

Study notes:
- Use this with the three previous `vfnrclip*` policy files as a full reference for API suffix semantics.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vfwmacc_4x4x4.c`
Purpose: policy-aware non-overloaded BF16 widening MAC tests.

Important symbols/configuration:
- Uses `_tu` wrappers such as `__riscv_sf_vfwmacc_4x4x4_f32mf2_tu`.
- Expected intrinsic calls are the same as non-policy, but trailing policy immediate changes from `3` to `2`.

Dependencies/integration role:
- Verifies that policy-aware versions preserve the old accumulator (`vd`) and encode tail-undisturbed behavior correctly.

Risks:
- Function names are slightly inconsistent in labels vs wrapper suffixes (`test_*_f32m1` but calling `_tu` wrapper), so careful reading is required.
- BF16 feature gating remains a prerequisite.

Study notes:
- Here the policy change is visible only in the final immediate; operand lists otherwise match non-policy tests.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmacc_2x8x2.c`
Purpose: policy-aware non-overloaded signed quad MAC tests for shape `2x8x2`.

Important symbols/configuration:
- `_tu` wrappers explicitly preserve destination.
- Expected intrinsic is `llvm.riscv.sf.vqmacc.2x8x2.*` with policy immediate `2`.

Dependencies/integration role:
- Confirms policy variants of tensor-style integer MACs reuse the same intrinsic family with different policy encoding.

Risks:
- Only the last immediate differs from non-policy, so regressions are easy to miss without FileCheck.

Study notes:
- This file is structurally identical to the overloaded non-policy version except for wrapper names and policy immediate.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmacc_4x8x4.c`
Purpose: policy-aware signed quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- `_tu` wrappers lower to `llvm.riscv.sf.vqmacc.4x8x4.*` with final immediate `2`.

Dependencies/integration role:
- Pins the policy-specific ABI for the alternate quad-MAC tensor shape.

Risks:
- Same one-immediate delta from non-policy; backend policy encoding changes would ripple widely.

Study notes:
- Good minimal example of how policy support is added to explicit non-overloaded wrappers.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccsu_2x8x2.c`
Purpose: policy-aware non-overloaded signed/unsigned quad MAC tests for shape `2x8x2`.

Important symbols/configuration:
- Uses explicit `_tu` wrappers and expects `llvm.riscv.sf.vqmaccsu.2x8x2.*` with immediate `2`.

Dependencies/integration role:
- Combines policy handling with mixed signedness dispatch.

Risks:
- Signedness remains encoded only in intrinsic naming, so generator bugs are easy to write and hard to spot manually.

Study notes:
- Same pattern as the non-policy `su` file, with policy immediate changed from `3` to `2`.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccsu_4x8x4.c`
Purpose: policy-aware mixed signed/unsigned quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccsu.4x8x4.*` with policy immediate `2`.

Dependencies/integration role:
- Extends `su` policy validation to the second tensor shape.

Risks:
- Confusion with `us` variant remains the main semantic risk.

Study notes:
- The family naming matrix is more important here than the function bodies, which are all single-call wrappers.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccu_2x8x2.c`
Purpose: policy-aware unsigned/unsigned quad MAC tests for shape `2x8x2`.

Important symbols/configuration:
- Explicit `_tu` wrappers.
- Verifies `llvm.riscv.sf.vqmaccu.2x8x2.*` with trailing `2`.

Dependencies/integration role:
- Ensures unsigned tensor-MAC policy wrappers survive Clang builtin lowering unchanged except for policy encoding.

Risks:
- Same intrinsic-stem ambiguity as other signedness variants.

Study notes:
- This is the unsigned counterpart of policy `sf_vqmacc_2x8x2.c`.

## `sources/llvm-project/clang/test/CodeGen/RISCV/sifive-intrinsics/policy/non-overloaded/sf_vqmaccu_4x8x4.c`
Purpose: policy-aware unsigned/unsigned quad MAC tests for shape `4x8x4`.

Important symbols/configuration:
- Requires `+xsfvqmaccqoq`.
- Checks `llvm.riscv.sf.vqmaccu.4x8x4.*` with policy immediate `2`.

Dependencies/integration role:
- Completes the policy-aware `vqmacc*` signedness/shape matrix in this subset.

Risks:
- Like all these files, it is mostly generator output; maintenance quality depends on keeping naming, feature flags, and final immediates synchronized.

Study notes:
- Across the `vqmacc*` policy files, the stable rule is: explicit `_tu` wrappers preserve `vd` and encode policy as `2`.
