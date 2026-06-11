## `sources/llvm-project/clang/test/CodeGen/aapcs-bitfield.c`
- Purpose: exhaustive IR regression test for ARM AAPCS bitfield lowering across little/big endian, `-faapcs-bitfield-load`, and `-fno-aapcs-bitfield-width`/default width behavior.
- Important symbols/config: many small structs (`st0`..`st17`, `zero_bitfield`, `zero_bitfield_ok`) and paired probe functions (`*_check_load`, `*_check_store`, `read_*`, `store_*`, `increment_*`). RUN lines cover `armv8-none-linux-eabi` and `armebv8-none-linux-eabi`, pipe IR through `opt -passes=mem2reg`, then check exact masks/shifts/loads/stores.
- Dependencies/integration: depends on Clang frontend ABI layout/codegen, LLVM IR canonicalization, and FileCheck. It is an ABI/codegen contract test, not a semantic C test.
- What it proves from visible cases:
  - Endianness changes extraction/insertion shifts and masks.
  - `volatile` can force wider or repeated read-modify-write sequences depending on flags.
  - `-fno-aapcs-bitfield-width` vs default width especially changes volatile access width for narrow base types (`st3`, `st4`, `st5`, `st9`, `st10`, `st16`).
  - Nested structs, packed structs, zero-width bitfields, and full-width bitfields all get dedicated coverage.
  - Some fields are expected to use byte accesses despite surrounding layout (`st4.c`, `st5.c`, `st17.c`), while others legitimately widen to container-sized accesses.
- Risks: very brittle to intentional IR reshaping, mem2reg changes, or ABI policy changes; broad surface means failures can come from layout, volatility, or RMW sequencing, not just one subsystem.
- Study notes: read it as a catalog of AAPCS rules. The most useful patterns are: endian-dependent `shl/ashr`, mask constants for stores, extra reloads under `-faapcs-bitfield-load`, and how zero-width bitfields split memory locations.

## `sources/llvm-project/clang/test/CodeGen/aapcs64-align.cpp`
- Purpose: checks AArch64 AAPCS64 layout/alignment and calling convention for large bitfields and `_BitInt(N)` members.
- Important symbols/config: `BITINT129/127/63/32/9/8` with `__builtin_offsetof`, plus `OverSizedBitfield`, `VeryOverSizedBitfield`, `RidiculouslyOverSizedBitfield`; built with `-triple aarch64-none-elf -O2 -fexperimental-max-bitint-width=1024`.
- Dependencies/integration: uses `extern "C"` to stabilize ABI expectations and FileCheck against returned offsets, emitted globals for `sizeof`/`alignof`, and argument passing in `g7/g8/g9`.
- Visible ABI rules under test:
  - `_BitInt(129)` and `_BitInt(127)` align to 16-byte offsets after a leading `char`.
  - Smaller `_BitInt` widths align down to 8/4/2/1 bytes as expected.
  - Bitfield width 64 uses an `i64` container and direct passing.
  - Width 128 uses an `i128` container/alignment and still passes directly.
  - Width 256 still aligns to 16 but expands to 32-byte size and crosses the PCS “pass directly” limit, so it is passed indirectly by pointer.
- Risks: exact ABI assumptions are target-specific; this test will move if AArch64 `_BitInt` or oversized-bitfield ABI policy changes.
- Study notes: this file is especially useful for separating “container type chosen for the bitfield” from “overall aggregate size/alignment” and from “PCS passing mode”.

## `sources/llvm-project/clang/test/CodeGen/aarch64-always-inline-feature-bug.c`
- Purpose: reproducer for a bug where `always_inline` was wrongly rejected when unrelated target features were disabled on the command line.
- Important symbols/config: `foo` is `always_inline` and `target("neon")`; TU is compiled with `+neon +sve -sve`.
- Dependencies/integration: frontend attribute/feature resolution only; FileCheck just ensures `bar` is emitted, meaning the TU compiled and inlining eligibility was not rejected.
- Risks: narrow regression check; it does not verify the exact inline IR, only that feature interaction no longer hard-errors.
- Study notes: the key contract is per-function target features must be evaluated against features actually needed by that function, not unrelated disabled features.

## `sources/llvm-project/clang/test/CodeGen/aarch64-execute-only.c`
- Purpose: driver test for AArch64 execute-only codegen feature selection.
- Important symbols/config: RUN lines use `-###` to inspect driver output for `-mexecute-only`, `-mno-execute-only`, and GCC-compatible aliases `-mpure-code` / `-mno-pure-code`. Dummy function `a` exists only to make the TU compile.
- Dependencies/integration: checks driver-to-cc1 feature forwarding via FileCheck on emitted command-line text, specifically presence/absence of `"+execute-only"`.
- Risks: only validates option plumbing, not generated machine code or section permissions.
- Study notes: this is a last-flag-wins test and also documents `-mpure-code` as a compatibility spelling of execute-only.

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_dup_neonq.c`
- Purpose: verifies ACLE NEON-to-SVE bridge intrinsic `svdup_neonq_*` lowers correctly for all supported element types.
- Important symbols/config: includes `<arm_neon_sve_bridge.h>`, supports both spelled and overloaded forms via `SVE_ACLE_FUNC`, and covers signed/unsigned integer, FP16/32/64, and BF16 types in both C and C++.
- Dependencies/integration: requires `+neon +sve +bf16`; checks lowering to `llvm.vector.insert.*` followed by `llvm.aarch64.sve.dupq.lane.*` with lane `0`. C++ checks confirm mangled entry points still lower identically.
- Integration role: frontend bridge intrinsic coverage between fixed-width NEON vectors and scalable SVE vectors.
- Risks: highly IR-shape-sensitive; any intrinsic renaming or different canonicalization would require mass check updates.
- Study notes: the pattern is consistent: insert the 128-bit NEON vector into the first segment of an SVE vector, then duplicate that quad across the scalable result.

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_get_neonq.c`
- Purpose: verifies `svget_neonq_*` extracts the first 128-bit NEON-sized segment from an SVE vector.
- Important symbols/config: same bridge header and `SVE_ACLE_FUNC` overload machinery as the dup test; covers the same scalar element families and C/C++ modes.
- Dependencies/integration: requires `+neon +sve +bf16`; checks direct lowering to `llvm.vector.extract.*(..., 0)`.
- Integration role: proves the “SVE to NEON” half of the bridge intrinsic family lowers without extra shuffles or lane manipulation.
- Risks: exact dependence on current LLVM vector-extract intrinsic naming and first-segment convention.
- Study notes: unlike `dup`, there is no intermediate SVE op; extraction is a pure `vector.extract` from scalable to fixed-width vector.

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/acle_neon_sve_bridge_set_neonq.c`
- Purpose: verifies `svset_neonq_*` replaces the first 128-bit NEON segment of an SVE vector with a supplied NEON vector.
- Important symbols/config: same bridge header, overload macro, type matrix, and C/C++ dual coverage as sibling bridge tests.
- Dependencies/integration: requires `+neon +sve +bf16`; checks lowering to a single `llvm.vector.insert.*` into segment `0`.
- Integration role: covers the “update SVE from NEON payload” bridge path used by ACLE wrappers.
- Risks: like the other bridge tests, fragile to intrinsic or canonicalization changes but intentionally so.
- Study notes: this file plus `get` and `dup` together define the bridge lowering vocabulary: `extract`, `insert`, and `insert+dupq.lane`.

## `sources/llvm-project/clang/test/CodeGen/aarch64_neon_sve_bridge_intrinsics/target.c`
- Purpose: semantic gating test for bridge intrinsics under function-level target attributes.
- Important symbols/config: `target_sve` is `target("sve")`; `target_svebf16` is `target("sve,bf16")`; `base` intentionally calls the same APIs without required features and carries `expected-error` annotations.
- Dependencies/integration: `-verify` mode plus `<arm_neon_sve_bridge.h>`. No IR matching; success is correct acceptance/rejection during semantic analysis.
- Integration role: ensures bridge APIs are only usable where the corresponding SVE/BF16 types are legal.
- Risks: diagnostic text is user-facing and can be brittle if wording changes.
- Study notes: visible errors show the real gate is often the SVE vector type itself, not just the intrinsic name.

## `sources/llvm-project/clang/test/CodeGen/abs-overflow.c`
- Purpose: checks `abs`/`__builtin_abs` codegen under wrapv, trapv, and signed-overflow sanitizer modes.
- Important symbols/config: `absi` calls external `abs`; `babsi` calls `__builtin_abs`. RUN lines compare `-fwrapv`, `-ftrapv`, and `-fsanitize=signed-integer-overflow`.
- Dependencies/integration: verifies use of `llvm.abs.i32(..., false)` under wrapping semantics, and overflow-checked negation via `llvm.ssub.with.overflow.i32` plus either `llvm.ubsantrap` or `__ubsan_handle_negate_overflow` under trapping/UBSan modes.
- Integration role: ensures overflow-sensitive lowering happens before/around builtin folding, especially for `INT_MIN`.
- Risks: CFG/intrinsic sequence is specific; optimizer or sanitizer lowering changes could require updates. Visible TODO notes missing `-ftrapv-handler` support.
- Study notes: the main distinction is whether `abs` can be represented as a non-poison LLVM abs intrinsic or must become explicit checked negation plus a conditional select.

## `sources/llvm-project/clang/test/CodeGen/address-safety-attr-flavors.cpp`
- Purpose: validates how Clang maps sanitizer enable/disable attributes to LLVM function attributes for ASan, KASan, HWASan, and KHWASan.
- Important symbols/config: `HasSanitizeAddress`, several `NoSanitize*` variants, and `DisableSanitizerInstrumentation`; RUN lines compile the same TU under each sanitizer flavor and check function attrs.
- Dependencies/integration: frontend attribute processing to IR attrs `sanitize_address`, `sanitize_hwaddress`, and `disable_sanitizer_instrumentation`.
- Visible rules:
  - ASan and KASan both emit `sanitize_address`.
  - HWASan and KHWASan both emit `sanitize_hwaddress`.
  - `no_sanitize("address")`, `no_sanitize_address`, and `no_sanitize("kernel-address")` suppress ASan/KASan but not HWASan.
  - `no_sanitize("hwaddress")` and `no_sanitize("kernel-hwaddress")` suppress HWASan/KHWASan but not ASan/KASan.
  - `disable_sanitizer_instrumentation` suppresses all of them and emits its own IR attr.
- Risks: attr spelling/semantics are cross-feature policy, so this test is sensitive to sanitizer-family unification changes.
- Study notes: this file is a good reference for the difference between sanitizer-family-specific suppression and the stronger “disable all sanitizer instrumentation” knob.
