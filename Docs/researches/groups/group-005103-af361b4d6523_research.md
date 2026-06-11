## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-ldst-intrinsics.c`
Purpose: exhaustive CodeGen coverage for AArch64/Arm BF16 NEON load/store intrinsics, including scalar-vector loads, lane loads/stores, dup forms, tuple `x2/x3/x4` forms, and structured `ld2/ld3/ld4` and `st2/st3/st4`.
Important symbols/configuration: `arm_neon.h`; `+neon +bf16`; dual RUN lines for `aarch64` and `armv8.6a-arm-none-eabi`; separate `CHECK64`/`CHECK32` expectations. Functions are thin wrappers such as `test_vld1_bf16`, `test_vld2_lane_bf16`, `test_vst4q_lane_bf16`.
Dependencies/integration role: validates Clang lowering to either plain LLVM loads/stores or target intrinsics like `@llvm.aarch64.neon.ld*` and `@llvm.arm.neon.vld*/vst*`. It also captures ABI differences: AArch64 returns structured BF16 tuples directly, while 32-bit Arm often coerces them through integer vectors with `bitcast`/`insertvalue`.
Risks/study notes: very brittle to IR-shape changes because checks pin exact `extractvalue`, `insertvalue`, `bitcast`, and lane index behavior. Lane coverage is example-based, not exhaustive; the commented-out invalid lane in `test_vld3q_lane_bf16` hints this file is also documenting bounds expectations.

## `sources/llvm-project/clang/test/CodeGen/AArch64/bf16-reinterpret-intrinsics.c`
Purpose: verifies that BF16 reinterpret intrinsics are emitted as representation-preserving bitcasts, not numeric conversions.
Important symbols/configuration: `arm_neon.h`; AArch64-only; RUN pipeline includes `opt -passes=mem2reg,sroa` to normalize IR before `FileCheck`. Coverage is bidirectional: `vreinterpret_bf16_*` and `vreinterpret_*_bf16` across signed/unsigned integer, float, polynomial, `p128`, and `f64` vector forms.
Dependencies/integration role: exercises frontend lowering of ACLE reinterpret intrinsics into LLVM `bitcast` chains, including awkward cases where scalar `i64`/`i128` or `<1 x i64>` temporaries appear for 64-bit payloads.
Risks/study notes: optimizer-normalized IR is part of the contract here, so mem2reg/SROA changes can legitimately break checks. The `f64`, `p64`, and `p128` cases are useful study points because they show where Clang must bridge between scalar and vector LLVM types instead of doing a single direct cast.

## `sources/llvm-project/clang/test/CodeGen/AArch64/branch-protection-attr.c`
Purpose: tests how per-function `target("branch-protection=...")` attributes map onto LLVM function attributes.
Important symbols/configuration: empty functions `none`, `std`, `btionly`, `paconly`, `leaf`, `bkey`, `pauthlr`, `gcs`, etc. RUN lines intentionally combine many command-line branch-protection flags so the source attribute must still produce the checked per-function IR attrs.
Dependencies/integration role: validates emission of attributes such as `"branch-target-enforcement"`, `"guarded-control-stack"`, `"sign-return-address"`, `"sign-return-address-key"`, and `"branch-protection-pauth-lr"`.
Risks/study notes: this is attribute-mapping coverage, not behavioral codegen coverage. The file is a good reference for accepted branch-protection spellings and how composite forms like `pac-ret+pc+bti` decompose in LLVM IR.

## `sources/llvm-project/clang/test/CodeGen/AArch64/builtin-shufflevector-fp8.c`
Purpose: verifies `__builtin_shufflevector` lowering for FP8 NEON-style vectors.
Important symbols/configuration: local typedefs for `int8x8_t`, `int8x16_t`, `mfloat8x8_t`, `mfloat8x16_t` using `neon_vector_type` and `__mfp8`. Static-mask tests are `test_8x8` and `test_8x16`; dynamic-mask tests are `test_8x8_v` and `test_8x16_v`.
Dependencies/integration role: shows that FP8 vectors are represented as `<N x i8>` in IR. Constant-index shuffles become one `shufflevector`; dynamic-index forms become masked per-lane extracts/inserts, with indices AND-masked by `7` or `15`.
Risks/study notes: dynamic cases are intentionally verbose and fragile because they check scalarized IR structure exactly. Useful study point: this file demonstrates frontend lowering of the builtin itself, not target-specific NEON shuffle instructions.

## `sources/llvm-project/clang/test/CodeGen/AArch64/byval-temp.c`
Purpose: regression test for arm64 ABI lowering of large aggregates and oversized `_BitInt`, specifically that Clang uses temporary stack slots instead of `byval` and emits lifetime markers at higher optimization.
Important symbols/configuration: `struct large`, `pass_large`, `pass_large_BitInt`, `example`, and `example_BitInt`; `_BitInt(129)` with `-fexperimental-max-bitint-width=1024`; separate `CHECK-O0` and `CHECK-O3`.
Dependencies/integration role: validates IR generation around `alloca`, `llvm.memset`, `llvm.memcpy`, `llvm.lifetime.start/end`, `dead_on_return`, and the sign-extension/truncation path used to materialize `i129` inside `i256` storage.
Risks/study notes: the test locks down ABI-sensitive details such as alloca count/order and temporary-lifetime scoping. The `_BitInt` path is especially useful because it exposes current storage-width choices rather than abstract source semantics.

## `sources/llvm-project/clang/test/CodeGen/AArch64/cpu-supports-target.c`
Purpose: tests AArch64 `__builtin_cpu_supports` lowering plus interaction with per-function `target(...)` attributes.
Important symbols/configuration: external `@__aarch64_cpu_features`; functions `check_all_features`, `neon_code`, `sve_code`, `code`, `test_versions`, and `test_long`. `neon_code` uses `target("simd")`; `sve_code` uses `target("sve")`.
Dependencies/integration role: verifies string parsing into feature-bit masks, direct bitmap tests against `@__aarch64_cpu_features`, and correct target attributes such as `"+fp-armv8,+neon"` or `"+fp-armv8,+fullfp16,+sve"` plus `vscale_range(1,16)`.
Risks/study notes: numeric masks are hard-coded, so any feature-bit renumbering or dependency-policy changes will ripple here. This file is useful for understanding which feature strings are accepted in grouped `__builtin_cpu_supports` queries.

## `sources/llvm-project/clang/test/CodeGen/AArch64/cpu-supports.c`
Purpose: smaller smoke test for AArch64 `__builtin_cpu_supports` lowering.
Important symbols/configuration: `main`, external `@__aarch64_cpu_features`, and feature queries for `"sb"`, `"sve2-aes+memtag"`, `"sme2+wfxt"`, and unsupported `"avx2"`.
Dependencies/integration role: confirms supported AArch64 feature strings become bitmap checks and that a non-AArch64 feature name folds to a constant-false branch in IR.
Risks/study notes: this is O0-style control-flow coverage, so IR is intentionally simple and branchy. The unsupported `avx2` case is the main negative-path signal.

## `sources/llvm-project/clang/test/CodeGen/AArch64/elf-pauthabi.c`
Purpose: checks module metadata emitted for the AArch64 ELF pointer-authentication ABI under different `-fptrauth-*` options.
Important symbols/configuration: many RUN lines, each enabling a different subset of ptrauth options; a single `foo()` is enough to force module emission. Checks focus on `!"aarch64-elf-pauthabi-platform"` and `!"aarch64-elf-pauthabi-version"` metadata entries.
Dependencies/integration role: validates that Clang encodes feature selections into the ABI version bitfield and keeps the platform constant.
Risks/study notes: this file is metadata-only; it does not validate function lowering. It is best read as a flag-to-version-map reference for the ELF pauth ABI surface.

## `sources/llvm-project/clang/test/CodeGen/AArch64/ext-vector-coercion.c`
Purpose: tests ABI coercion and IR lowering for a struct containing a 3-lane ext-vector in a union.
Important symbols/configuration: `float3`, `struct Vec3`, and `add(struct Vec3 a)`. Target is `arm64-apple-macosx`; vector support comes from `ext_vector_type(3)`.
Dependencies/integration role: shows that the struct is passed/returned as `i128`, loaded as `<4 x float>`, narrowed with `shufflevector` to logical `<3 x float>`, then widened back to padded `<4 x float>` storage for the return value.
Risks/study notes: the test depends on 16-byte-aligned padded storage for a 3-element vector and on a specific union layout. Good study target for understanding how non-power-of-two vector widths are represented in ABI-facing IR.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fix-cortex-a53-835769.c`
Purpose: verifies when Clang enables the Cortex-A53 erratum 835769 workaround and what assembly effect it has.
Important symbols/configuration: `f_load_madd_64`; RUN lines cover default AArch64, explicit `-mfix`/`-mno-fix`, Android/OHOS defaults, and `-march`/`-mcpu` overrides.
Dependencies/integration role: checks backend output for `ldr`, optional inserted `nop`, then `madd`. The presence of `nop` is the user-visible artifact of the workaround.
Risks/study notes: deliberately minimal pattern coverage; backend instruction scheduling changes could alter nearby code and require updates. The OS-default cases are as important as the explicit flags.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fixed-register-global.c`
Purpose: regression test for global register variables with `-ffixed-*` on AArch64.
Important symbols/configuration: `register TYPE x15 __asm__("x15");`, `foo()`, and `TYPE` defaulting to `long`. RUN lines check success with `-ffixed-x15` and diagnostics without it or with `TYPE=short`.
Dependencies/integration role: exercises frontend validation that `x15` is only usable as a global register variable when reserved and when the source type size matches the hardware register width.
Risks/study notes: diagnostic-only coverage, not IR coverage. The test is narrow by design: it documents one accepted reservation path and two failure modes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-dependencies.c`
Purpose: documents and tests dependency expansion for AArch64 FMV `target_version` features and their mangled names.
Important symbols/configuration: many overloaded `fmv(void)` definitions, one per feature, plus `default` and `caller()`. Checks inspect both generated symbol names like `@fmv._Maes` and expanded `"target-features"` attribute sets.
Dependencies/integration role: validates that each FMV feature pulls in the required LLVM target features, such as `aes -> +aes,+fp-armv8,+neon` or SVE-family features adding `+fullfp16,+sve`.
Risks/study notes: very sensitive to ACLE dependency rules and mangling policy. This file is a compact map from source FMV feature names to backend feature closures.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-detection.c`
Purpose: exhaustive test of runtime FMV resolver generation and feature detection ordering.
Important symbols/configuration: `@fmv = weak_odr ifunc`, many generated `fmv._M...` versions from `target_clones` and `target_version`, external `@__aarch64_cpu_features`, resolver `@fmv.resolver`, and `caller()`.
Dependencies/integration role: validates ifunc-based dispatch, call to `__init_cpu_features_resolver`, exact bitmap tests for each feature group, variant naming, and attribute differences such as `vscale_range(1,16)` for SVE/SME-related versions.
Risks/study notes: this is one of the most brittle files in the set because it fixes exact resolver order, exact bitmasks, and exact generated names. It is the main study reference for how Clang lowers AArch64 FMV into an IR resolver ladder.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-duplicate-mangled-name.c`
Purpose: negative coverage for FMV cases where different declarations would produce the same mangled version name.
Important symbols/configuration: four preprocessor modes testing implicit default collisions, explicit default collisions, explicit `target_version(...;priority=...)` collisions, and `target_clones` priority collisions. Uses `-verify` diagnostics rather than `FileCheck`.
Dependencies/integration role: ensures Clang detects duplicate FMV symbol identities like `foo.default` or `foo._Maes` early and points to the previous definition.
Risks/study notes: purely semantic/diagnostic; it does not exercise resolver generation. Best read as a specification of when priority annotations do and do not make a version name unique.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-explicit-priority.c`
Purpose: tests explicit FMV `priority=` ordering and propagation of priority metadata into IR.
Important symbols/configuration: `foo` versions with `lse;priority=30`, `aes;priority=20`, `sve;priority=10`, and `default`; `bar` with `target_clones("sme;priority=3", "bti;priority=2", "mops;priority=1", "default")`.
Dependencies/integration role: verifies resolver ordering follows declared priority rather than inferred feature priority, and that emitted attributes carry `"fmv-features"="P...,feature"` markers plus target-feature expansions.
Risks/study notes: combines two contracts in one file: dispatch order and metadata spelling. Good study file for explicit-priority semantics because the chosen features have very different natural dependency shapes.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-features.c`
Purpose: tests raw `"fmv-features"` metadata emission without dependency expansion.
Important symbols/configuration: many `fmv` versions, one intentionally unordered and duplicated feature list `crc+bti+bti+bti+aes+aes+bf16`, a rejected `non_existent_extension`, and `default`.
Dependencies/integration role: checks that mangled names are canonicalized and duplicates removed, while the IR attribute stores the source-level FMV feature list in normalized form such as `"aes,bf16,bti,crc"`.
Risks/study notes: subtle distinction from `fmv-dependencies.c`: here the focus is metadata propagation, not backend feature closure. The unordered-duplicate case is the key normalization example.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-mix-explicit-implicit-default.c`
Purpose: tests how ordinary declarations/definitions interact with `target_version("default")`, both with FMV enabled and disabled.
Important symbols/configuration: six small function families covering declaration-first vs definition-first and explicit-default vs implicit-default arrangements, plus `caller1` through `caller6`. Second RUN line disables FMV with `-target-feature -fmv`.
Dependencies/integration role: with FMV enabled, default-capable functions become ifuncs with trivial resolvers returning `.default`; with FMV disabled, the same source collapses to ordinary unmangled functions and calls.
Risks/study notes: this is mostly about declaration-merging policy, not feature dispatch. It is a useful study file for when Clang chooses to synthesize an ifunc even if only a default version exists.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-priority.c`
Purpose: validates FMV resolver priority when competing versions have expanded dependencies, ensuring priority is based on declared features rather than dependency side effects.
Important symbols/configuration: declarations for `fn` with `target_version("sme2+wfxt")` and `target_version("sme2+rcpc2")`, plus a defined `default` and `call()`. The comment at top explains the intended priority bit ordering.
Dependencies/integration role: checks resolver chooses `fn._Msme2Mwfxt` before `fn._Mrcpc2Msme2` when both match, despite shared dependency expansion.
Risks/study notes: the file relies on resolver emission behavior from declarations alone; bodies are only provided for `default`. The numeric masks encode both feature presence and the dependency-expanded matching set.

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-resolver-emission.c`
Purpose: tests when Clang emits FMV ifuncs/resolvers versus plain declarations, based on default-version presence, use sites, linkage, and `target_clones`.
Important symbols/configuration: many small cases including `used_before_default_def`, `used_after_default_decl`, `used_no_default`, `not_used_with_default`, `indirect_use`, `internal_func`, `linkonce_func`, `clones_with_default`, and `clones_without_default`.
Dependencies/integration role: validates emission policy for `weak_odr ifunc`, `internal ifunc`, resolver bodies calling `__init_cpu_features_resolver`, direct calls, and taking the address of an ifunc for indirect calls.
Risks/study notes: this is policy-heavy rather than feature-heavy; the interesting part is symbol and resolver emission timing, not dispatch complexity. It is the main reference in this set for how FMV interacts with linkage and whether a default definition is present or only declared.
