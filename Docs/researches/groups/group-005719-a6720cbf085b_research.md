## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector2.c`
- Purpose: broad z14 `-fzvector` codegen regression suite for SystemZ vector builtins, checking both LLVM IR lowering and final mnemonics.
- Important symbols: `test_core`, `test_compare`, `test_integer`, `test_float`; large set of `volatile` globals forces materialized loads/stores across signed/unsigned/bool/FP vector types.
- Configuration: `-target-cpu z14`, `-triple s390x-linux-gnu`, `-O2`, `-fzvector`, `-flax-vector-conversions=none`, with dual `FileCheck` modes for IR and asm.
- Dependencies: `<vecintrin.h>` front-end wrappers, SystemZ-specific LLVM intrinsics such as `llvm.s390.vperm`, `vlbb`, `vfcesbs`, `vmslg`, plus generic IR ops like `extractelement`, `insertelement`, `shufflevector`, `llvm.fma`, `llvm.ctpop`.
- Integration role: validates Clang builtin selection, immediate handling, type overloading, and backend instruction selection for core permute/load/store/compare/bitwise/FP operations.
- Risks: very check-dense and mnemonic-specific, so backend canonicalization changes can break the test even if semantics stay correct; some checks intentionally rely on exact poison/shuffle forms.
- Study notes: useful as a feature map of z14 vector support; read by builtin family rather than top-to-bottom.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3-constrained.c`
- Purpose: verifies z15 vector conversions under strict FP exception semantics use constrained LLVM intrinsics instead of ordinary `sitofp`/`fptosi` style IR.
- Important symbols: `test_core` covers endian-reversing/reordering fused forms; `test_float` covers `vec_double`, `vec_float`, `vec_signed`, `vec_unsigned`.
- Configuration: same zvector options as other suites plus `-target-cpu z15` and `-ffp-exception-behavior=strict`.
- Dependencies: `<vecintrin.h>` and `llvm.experimental.constrained.*` intrinsics; asm checks ensure constrained IR still selects normal z15 instructions (`vcdgb`, `vcefb`, `vclfeb`, etc.).
- Integration role: regression coverage for the front end’s strict-FP lowering path on SystemZ vector builtins.
- Risks: constrained intrinsic metadata shape is intentionally checked loosely, but any change in strict-FP policy or intrinsic naming will require test updates.
- Study notes: compare directly against `builtins-systemz-zvector3.c` to see exactly which conversions become constrained.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3-error.c`
- Purpose: negative semantic test for z15 vector doubleword shift builtins that require constant immediates.
- Important symbols: `test_integer` calls `vec_sldb` and `vec_srdb` across many vector element types with non-constant `idx`.
- Configuration: `-fsyntax-only -verify` on z15 with zvector enabled.
- Dependencies: `<vecintrin.h>` overload set and builtin diagnostics from `__builtin_s390_vsld` / `__builtin_s390_vsrd`.
- Integration role: ensures Clang rejects dynamic immediates and emits both overload-resolution and constant-range diagnostics, including notes from header wrappers.
- Risks: expected-note line counts in `vecintrin.h` are brittle if header layout changes.
- Study notes: the repeated matrix shows these builtins are type-generic but immediate-restricted uniformly across vector kinds.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector3.c`
- Purpose: z15 positive codegen suite for newer vector builtins beyond the z14 set, especially byte-reverse loads/stores, string-search, and conversion builtins.
- Important symbols: `test_core`, `test_integer`, `test_string`, `test_float`; extensive globals exercise many overloads, including `__int128` vectors and condition-code out-parameter `cc`.
- Configuration: `-target-cpu z15`, optimized IR and asm checked separately.
- Dependencies: `<vecintrin.h>`; SystemZ intrinsics like `vsld`, `vsrd`, `vstrs*`; backend combines patterns into endian-aware instructions such as `vlbrh`, `vlebrf`, `vsterg`.
- Integration role: proves Clang header builtins and SelectionDAG/isel patterns expose z15 instructions and fused idioms correctly.
- Risks: many checks depend on pattern combining rather than only direct builtin lowering, so optimizer/isel reshaping can cause churn.
- Study notes: `test_core` is especially valuable for understanding byte/element reverse fusion opportunities in the backend.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector4-error.c`
- Purpose: negative test for z16 NNP-assist half/float conversion builtins with immediate mode operands.
- Important symbols: `test_nnp_assist` exercises `vec_extend_to_fp32_hi/lo`, `vec_round_from_fp32`, `vec_convert_to_fp16`, `vec_convert_from_fp16`.
- Configuration: `-target-cpu z16`, syntax-only verification mode.
- Dependencies: `<vecintrin.h>` wrappers around `__builtin_s390_vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, `vcnf`.
- Integration role: locks down constant-argument validation and accepted range `[0, 15]`.
- Risks: exact builtin names appear in diagnostics, so internal renames or wrapper refactors may require updates.
- Study notes: the test defines the user-facing contract for the z16 immediate control field more clearly than the positive test alone.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector4.c`
- Purpose: positive z16 codegen coverage for NNP-assist vector FP16/FP32 conversion builtins.
- Important symbols: single `test_nnp_assist` function, with low/high boundary immediates `0` and `15` for each builtin.
- Configuration: `-target-cpu z16`, `-O2`, zvector enabled.
- Dependencies: `<vecintrin.h>` and SystemZ intrinsics `llvm.s390.vclfnhs`, `vclfnls`, `vcrnfs`, `vcfn`, `vcnf`.
- Integration role: verifies builtin overloading and immediate forwarding into both IR intrinsic calls and z16 mnemonics.
- Risks: IR checks for `vcfn`/`vcnf` appear typo-prone because they depend on exact textual call formatting.
- Study notes: minimal file; pair with the error variant to understand legality versus lowering.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector5-error.c`
- Purpose: negative test for z17 `vec_evaluate` builtin requiring an immediate truth-table selector.
- Important symbols: `test_integer` calls `vec_evaluate(..., idx)` over almost every vector element kind, including 128-bit and bool vectors.
- Configuration: `-target-cpu z17`, syntax-only verify.
- Dependencies: `<vecintrin.h>` overloads and `__builtin_s390_veval` diagnostics.
- Integration role: confirms non-constant fourth argument is rejected consistently across overloads and that header candidate notes remain exposed.
- Risks: expected note counts reference header layout; broad overload coverage means header edits can cause many failures at once.
- Study notes: shows `vec_evaluate` is meant as an immediate-controlled ternary logic primitive, not a runtime-selected operation.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz-zvector5.c`
- Purpose: z17 positive codegen suite for newest vector facilities: element-mask generation, blends, 128-bit compares/arithmetic, ternary evaluate, and widened multiply-add families.
- Important symbols: `test_core`, `test_compare`, `test_integer`; globals include full 128-bit signed/unsigned/bool vector space.
- Configuration: `-target-cpu z17`, optimized IR plus asm checks.
- Dependencies: `<vecintrin.h>` and many SystemZ intrinsics such as `vgem*`, `veval`, `vavgq`, `vmahq`, `vmeg`, `vmog`, plus generic `icmp`, `ctlz`, `cttz`.
- Integration role: regression net for both front-end builtin exposure and backend support for z17’s 128-bit vector instruction set.
- Risks: 128-bit vector IR is represented partly as `i128` and partly as `<1 x i128>`-like comparisons; representation changes could invalidate exact checks.
- Study notes: especially useful for mapping signed vs unsigned 128-bit instruction pairs (`vchq` vs `vchlq`, `vmxq` vs `vmxlq`).

## `sources/llvm-project/clang/test/CodeGen/SystemZ/builtins-systemz.c`
- Purpose: codegen coverage for non-zvector SystemZ builtins, mainly hardware transactional memory and one EH helper.
- Important symbols: `test_htm1`, `test_htmxl1`, `test_eh_return_data_regno`; globals `g`, `global_tdb`, `global`.
- Configuration: `-target-cpu zEC12`, tested in both C and C++ modes.
- Dependencies: `<htmintrin.h>`, `<htmxlintrin.h>`, LLVM intrinsics like `llvm.s390.tbegin`, `tend`, `tabort`, `ntstg`, `ppa.txassist`, `etnd`.
- Integration role: checks direct builtin lowering and library-style wrapper APIs (`__TM_*`) map to the same backend operations.
- Risks: `__TM_*` helper result semantics are not checked deeply here; most assertions only ensure calls exist, not surrounding control logic.
- Study notes: good entry point for SystemZ HTM support, especially `tbegin_retry*` lowering into `txassist`.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/encoding.c`
- Purpose: z/OS-specific smoke test ensuring emitted assembly file encoding is IBM-1047.
- Important symbols: trivial `foo`; the real assertion is the `ls -T` output.
- Configuration: requires both `system-zos` and `systemz-registered-target`; emits assembly with `-triple s390x-ibm-zos`.
- Dependencies: host `ls -T` behavior and the assembler output file, not LLVM IR content.
- Integration role: guards platform-specific text encoding behavior in the driver/codegen pipeline.
- Risks: external tool output format may be environment-sensitive.
- Study notes: this is infrastructure validation, not semantic codegen testing.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/fp16.c`
- Purpose: verifies plain `_fp16` arithmetic on s390x lowers through `half` loads/stores with widen-to-float, operate in float, truncate back to half.
- Important symbols: single function `f(__fp16 *a, ... )`.
- Configuration: LLVM IR only, no target CPU feature requirement beyond `s390x-linux-gnu`.
- Dependencies: generic IR FP ops; no SystemZ-specific intrinsic use.
- Integration role: regression test for front-end type lowering and ABI handling of `__fp16` memory values on SystemZ.
- Risks: exact unoptimized alloca/load/store shape is checked, so IR canonicalization at `-O0` matters.
- Study notes: useful contrast with zvector FP16 tests, which cover dedicated vector conversion instructions.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i128-16Al.c`
- Purpose: tests GNU `__atomic_*` builtins on naturally aligned 16-byte `__int128`, expecting direct atomic IR rather than libcalls.
- Important symbols: global `Ptr`, `Ret`, `Val`, `Exp`, `Des`; functions `f1`-`f20` cover load/store/exchange/CAS/fetch-op families.
- Configuration: `-O1`, autogenerated `FileCheck` assertions.
- Dependencies: `<stdatomic.h>`, `<stdint.h>`, IR atomics `load atomic`, `store atomic`, `atomicrmw`, `cmpxchg`, plus TBAA metadata.
- Integration role: confirms front-end expansion path for aligned 128-bit atomics on SystemZ targets that can represent them in LLVM IR directly.
- Risks: comments mention autogenerated checks and sensitivity to optimizer behavior; TBAA metadata names are also checked.
- Study notes: compare with the 8-byte-aligned variant to separate alignment legality from operation selection.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i128-8Al.c`
- Purpose: same GNU `__atomic_*` surface as the aligned variant, but for default 8-byte-aligned `__int128`.
- Important symbols: same `f1`-`f20` matrix and global operands.
- Configuration: `-O1`; comments note historical optimization differences after a MemCpyOpt change.
- Dependencies: same atomic IR operations, but with alignment `8` instead of `16`.
- Integration role: documents that Clang still emits first-class 128-bit atomic IR even when source alignment is 8 on this target/test setup.
- Risks: the file header says “resulting in libcalls,” but visible checks expect direct atomic IR; that mismatch is a study hazard and suggests historical drift in comments.
- Study notes: treat the checks, not the stale comment, as authoritative.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i16.c`
- Purpose: scalar baseline for GNU `__atomic_*` lowering on `int16_t`.
- Important symbols: `f1`-`f20` systematically cover all standard load/store/exchange/CAS/fetch-and-op combinations.
- Configuration: `-O1`, autogenerated checks.
- Dependencies: `<stdatomic.h>`, `<stdint.h>`, generic IR atomics with align `2`.
- Integration role: provides low-width reference behavior against which wider SystemZ-specific cases can be compared.
- Risks: no target-specific mnemonic checks, so this only validates IR selection, not backend instruction choice.
- Study notes: the function numbering pattern matches the i8/i32/i64/i128 suites, making cross-file comparison easy.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i32.c`
- Purpose: same GNU `__atomic_*` coverage for `int32_t`.
- Important symbols: `f1`-`f20`; each maps directly to one atomic IR idiom with align `4`.
- Configuration: `-O1`, autogenerated checks.
- Dependencies: `<stdatomic.h>`, `<stdint.h>`, generic atomic IR.
- Integration role: checks ordinary 32-bit atomic lowering on SystemZ without introducing target-specific special cases.
- Risks: mostly mechanical coverage; failures usually indicate front-end builtin regression rather than ABI subtleties.
- Study notes: good mid-width reference for understanding the autogenerated test pattern.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i64.c`
- Purpose: GNU `__atomic_*` lowering coverage for `int64_t`.
- Important symbols: `f1`-`f20`; same operation matrix as sibling files, align `8`.
- Configuration: `-O1`, autogenerated checks.
- Dependencies: generic atomic IR and standard headers.
- Integration role: validates native-word atomic lowering on s390x, a common ABI-critical width.
- Risks: again IR-only; backend instruction differences are out of scope here.
- Study notes: useful as the closest scalar analogue to some SystemZ builtin operations that also manipulate 64-bit quantities.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/gnu-atomic-builtins-i8.c`
- Purpose: GNU `__atomic_*` lowering coverage for `int8_t`.
- Important symbols: `f1`-`f20`; align `1` versions of the standard atomic builtin family.
- Configuration: `-O1`, autogenerated checks.
- Dependencies: generic atomic IR and standard headers.
- Integration role: low-width scalar regression anchor, ensuring no special-case regressions in smallest-width atomics.
- Risks: operation legality is trivial here; most maintenance burden is keeping autogenerated patterns synced with IR formatting.
- Study notes: together with i16/i32/i64, this establishes the scalar atomic baseline before the i128 special cases.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-2.c`
- Purpose: checks that `-mbackchain` sets a `"backchain"` function attribute in emitted IR.
- Important symbols: trivial `foo`.
- Configuration: driver invocation through `%clang`, target `s390x-linux`, emits LLVM IR.
- Dependencies: SystemZ target attribute plumbing rather than language/library features.
- Integration role: guards command-line option propagation from driver/cc1 into IR attributes.
- Risks: attribute spelling is hard-coded.
- Study notes: pair with `mbackchain.c` and `mbackchain-3.c` for cc1 vs driver and positive vs negative coverage.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-3.c`
- Purpose: negative counterpart ensuring `-mno-backchain` omits the `"backchain"` IR attribute.
- Important symbols: trivial `foo`.
- Configuration: driver mode, `s390x-linux`, emit LLVM IR.
- Dependencies: same option plumbing path as the positive test.
- Integration role: verifies explicit disable wins and avoids stale attribute emission.
- Risks: only checks absence, so it would not catch an incorrect alternative encoding of the same policy.
- Study notes: minimal but important for option override behavior.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain-4.c`
- Purpose: assembly-level test for function-level `target("backchain")` attribute affecting return-address access codegen.
- Important symbols: `foo` returns `__builtin_return_address(1)`.
- Configuration: requires registered SystemZ target, compiles with `-O1` to asm.
- Dependencies: SystemZ frame layout knowledge and backend expansion of `__builtin_return_address`.
- Integration role: proves per-function target attributes influence prologue/frame expectations, not just IR metadata.
- Risks: highly ABI/layout-specific; stack slot offset `112(%r1)` is exact and may change if backend frame conventions evolve.
- Study notes: complements the IR attribute tests by checking an observable behavioral consequence.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/mbackchain.c`
- Purpose: cc1-level positive test for `-mbackchain` emitting the `"backchain"` attribute.
- Important symbols: trivial `foo`.
- Configuration: `%clang_cc1 -mbackchain -triple s390x-linux`.
- Dependencies: cc1 option handling.
- Integration role: isolates frontend option parsing from driver behavior covered in `mbackchain-2.c`.
- Risks: duplicates the positive case intentionally; low semantic breadth.
- Study notes: useful if driver and cc1 regress independently.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/s390x-packed-struct-func-arg.c`
- Purpose: ABI/codegen test for passing a packed subobject of a non-packed struct type as a function argument.
- Important symbols: `struct S0`, packed `struct S1`, `f(struct S0)`, `g(void)`.
- Configuration: `-target-cpu z13`, emit LLVM IR.
- Dependencies: struct layout, bit-field handling, and memcpy-based argument materialization.
- Integration role: checks that loading `g.S0_member` from a packed container copies into an aligned temporary before passing as `struct S0`.
- Risks: exact `alloca` alignment and `memcpy` emission are ABI-sensitive and optimizer-sensitive.
- Study notes: a compact example of how packed storage and formal parameter ABI type can diverge.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/strictfp_builtins.c`
- Purpose: verifies strict-FP classification builtins on SystemZ lower to target-specific test-data-class intrinsics when exceptions may trap.
- Important symbols: `test_isnan_*`, `test_isinf_*`, `test_isfinite_*` for `_Float16`, `float`, `double`, `long double`.
- Configuration: `#pragma float_control(except, on)` and `-ffp-exception-behavior=maytrap`.
- Dependencies: `llvm.s390.tdc.f16/f32/f64/f128` intrinsics.
- Integration role: ensures Clang does not expand these builtins through generic comparisons that could violate strict exception semantics.
- Risks: long-double checks depend on exact ABI representation as `fp128` in this test.
- Study notes: the immediate masks `15`, `48`, and `4032` encode the tested FP classes; this file documents those mappings indirectly.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/sync-builtins-i128-16Al.c`
- Purpose: tests legacy `__sync_*` builtins on naturally aligned 16-byte `__int128`.
- Important symbols: globals `Ptr`, `Val`, `OldVal`; functions `f1`-`f18` cover fetch/op, op/fetch, CAS, lock, swap, plus a statement-expression case.
- Configuration: `-O1`, autogenerated checks.
- Dependencies: generic atomic IR, `cmpxchg`, `atomicrmw`, TBAA metadata.
- Integration role: ensures old GNU sync builtins still lower correctly for aligned 128-bit values and obey seq_cst/release semantics.
- Risks: statement-expression test depends on subtle temporary alignment and `cmpxchg` formation; metadata names are checked.
- Study notes: compare with `__atomic_*` tests to see legacy API semantics encoded in IR shapes.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/sync-builtins-i128-8Al.c`
- Purpose: diagnostic test for underaligned 128-bit `__sync_*` operations.
- Important symbols: `Ptr` aligned to 8; functions `f1`-`f4` trigger different `__sync_*` families.
- Configuration: emit LLVM IR while checking stderr warnings with `2>&1 | FileCheck`.
- Dependencies: warning path in Clang semantic/codegen handling of `__sync` builtins.
- Integration role: enforces the policy that `__sync` on underaligned 16-byte objects warns and suggests `__atomic`.
- Risks: warning text is exact and user-facing.
- Study notes: unlike `__atomic`, these builtins have a stronger natural-alignment requirement in this test suite.

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi-vector.c`
- Purpose: comprehensive ABI test for vector and vector-like aggregate passing/returning/varargs on s390x, with and without vector facility enabled.
- Important symbols: many typedefs from 1-byte to 32-byte vector sizes, `align` global, `pass_*` functions, `pass_agg_*` functions, and `va_*` / `va_agg_*` vararg extractors.
- Configuration: multiple RUN lines cover default target, `+vector`, and CPUs z13 through z17 / arch11 through arch15; uses `CHECK` vs `CHECK-VECTOR` to distinguish ABI modes.
- Dependencies: SystemZ ABI lowering rules, vector facility availability, `__builtin_va_list` layout (`__va_list_tag`), and sret vs direct-return decisions.
- Integration role: central regression file for calling convention changes, vector alignment differences, vector-like aggregate classification, and variadic argument access rules.
- Risks: extremely sensitive to ABI lowering details and IR argument attributes; any calling-convention tweak will produce large fallout.
- Study notes: start with `align` and small `pass_*` examples to learn the no-vector vs vector ABI split, then study the `va_*` sections for register-save-area versus overflow-area handling.
