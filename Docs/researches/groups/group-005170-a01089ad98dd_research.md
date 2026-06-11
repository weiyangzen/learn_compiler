## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-amo.c`
Purpose: CodeGen regression test for PowerPC AMO builtins, checking Clang lowers typed C builtins to the expected `llvm.ppc.amo.*` intrinsics on both `powerpc64le-unknown-unknown` and `powerpc64-ibm-aix` with `-target-cpu pwr9`.

Important symbols/configuration: The test covers load-with-update/load-and-test (`__builtin_amo_lwat`, `ldat`, signed `_s` variants), conditional loads (`*.cond`), stores (`stwat/stdat`), and compare-style forms (`*.csne`). Immediate operands like `0`, `3`, `5`, `8`, `24`, `25` are asserted to survive into the intrinsic call. CHECK lines also verify ABI details such as `signext` vs `zeroext`, pointer capture/writeonly attributes, and TBAA nodes for `int` and `long`.

Dependencies: Depends on Clang builtin definitions, PowerPC backend intrinsic selection, and `FileCheck`. AIX has its own check prefix because function linkage spelling differs (`dso_local` absent in expected text).

Integration role: This file validates the builtin-to-IR boundary for atomics/AMO-style operations before instruction selection. It is especially about semantic preservation of operand width, signedness, and immediate mode bits rather than machine encoding.

Risks: Coverage is broad but shallow: it verifies emitted LLVM IR names and attributes, not execution behavior or invalid-immediate diagnostics. Signed and unsigned variants intentionally map to the same intrinsic in some cases, so correctness relies on ABI/sign-extension behavior being preserved.

Study notes: Watch the pattern that signedness affects parameter attributes, while the intrinsic name often stays width-based (`lwat`, `ldat`). The final TBAA checks matter because these tests also pin the IR metadata shape, which can cause churn if Clang’s metadata emission changes.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-bcd-assist.c`
Purpose: Verifies lowering of PowerPC BCD-assist builtins and ensures they are rejected on 32-bit targets.

Important symbols/configuration: `__cdtbcd`, `__cbcdtd`, and `__addg6s` are exercised with both `long long` and `unsigned int` inputs. The IR is expected to use 64-bit intrinsics like `@llvm.ppc.cdtbcdd`, `@llvm.ppc.cbcdtdd`, and `@llvm.ppc.addg6sd`; 32-bit C inputs are zero-extended to i64 and truncated back. `REQUIRES: powerpc-registered-target` and the `CHECK-32-ERROR` prefix pin the unsupported-target diagnostic.

Dependencies: Depends on builtin macro exposure, PowerPC intrinsic lowering, and frontend target-width gating. Runs on Linux and AIX 64-bit triples plus a negative AIX 32-bit case.

Integration role: This is a frontend/codegen contract test for builtins whose real hardware interface is 64-bit only. It ensures Clang accepts convenient narrower C types while still routing through the canonical 64-bit intrinsic.

Risks: The test does not explore signed 32-bit behavior or constant-folding. It also hardcodes exact diagnostic fragments, so wording changes in builtin declarations or error formatting will break it.

Study notes: The key detail is that “available on 64-bit targets” is enforced before IR generation for 32-bit triples. For the accepted cases, type adaptation is purely IR width conversion around a 64-bit intrinsic call.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-build-pair-mma.c`
Purpose: Checks endian-sensitive lowering of MMA/VSX “build” builtins that assemble `__vector_quad` and `__vector_pair` values from vector components.

Important symbols/configuration: `__builtin_mma_build_acc` must lower to `@llvm.ppc.mma.assemble.acc`; `__builtin_vsx_build_pair` must lower to `@llvm.ppc.vsx.assemble.pair`. The `CHECK-LE` and `CHECK-BE` prefixes prove operand order reverses between little- and big-endian targets. `CHECK-LE-NOOPT` additionally locks down the unoptimized stack/alloca form at `-O0`.

Dependencies: Depends on Power10 target support (`-target-cpu pwr10`), special frontend types `__vector_quad` and `__vector_pair`, and backend knowledge of endian lane ordering. TBAA metadata for these opaque vector aggregate types is also checked.

Integration role: This is a precise ABI-facing test for how Clang constructs wide MMA container types in LLVM IR. Operand ordering is the important semantic, since the same source builtin must produce different intrinsic argument order across endianness.

Risks: The local variables `vq` and `vp` are loaded but unused except to force type materialization; that makes the test partly about optimization behavior. Any change in `-O0` IR shape or alloca strategy can cause brittle failures without semantic regressions.

Study notes: The source is intentionally simple, but the checks capture three layers: type materialization, endian-aware argument permutation, and metadata/alignment for 64-byte and 32-byte stores.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-cache.c`
Purpose: Smoke test that `__builtin_dcbf` accepts addresses of multiple scalar and array element types and always lowers to `@llvm.ppc.dcbf(ptr ...)`.

Important symbols/configuration: Globals `A`/`B`/`C`/`D`/`E`/`F` and matching local parameters cover `int`, `float`, and `double`, both scalar and array element addressing. The test uses one Linux triple and only checks for intrinsic presence, not full IR structure.

Dependencies: Depends on builtin address acceptance in the frontend and PowerPC backend emission of the cache-management intrinsic.

Integration role: This file protects the type-generic surface of the cache-flush builtin. It confirms the builtin operates on addresses regardless of pointee type, which is relevant because the intrinsic itself is typeless aside from `ptr`.

Risks: It does not verify alignment, volatility, or whether different source expressions produce the correct address arithmetic; the `CHECK` lines only assert intrinsic calls exist.

Study notes: This is a minimal coverage test. The main takeaway is that builtin selection ignores pointee element type and normalizes everything to a pointer argument in IR.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-crypto-disabled.c`
Purpose: Negative test ensuring crypto builtins are unavailable when `-crypto` is disabled, and that some vector crypto helpers also require `-power8-vector`.

Important symbols/configuration: Includes `<altivec.h>` and calls exposed forms like `__builtin_crypto_vsbox`, `vcipher`, `vncipher`, `vshasigmaw`, `vshasigmad`, plus `vpmsumb`/`vpermxor`. The main check expects “use of unknown builtin” diagnostics. A separate `CHECK-P8V` prefix covers the case where `-power8-vector` is also disabled.

Dependencies: Depends on builtin exposure through `altivec.h`, target feature gating, and diagnostic emission. The test uses both little- and big-endian pwr8 64-bit targets.

Integration role: This is feature-gating coverage for the frontend’s builtin registration layer. It ensures unsupported builtins are not silently accepted or partially lowered when hardware features are absent.

Risks: It checks only unknown-builtin diagnostics, not more specific feature-required errors. Because the code intentionally omits semicolons after vector initializers in LLVM style tests, it is relying on the exact canonical source pattern used in this suite.

Study notes: Distinguish two classes here: AES/SHA builtins need `-mcrypto`; some polynomial/permutation helpers are exposed under the same naming family but additionally depend on `-mpower8-vector`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-crypto.c`
Purpose: Positive CodeGen coverage for Power8 crypto/vector builtins and their `altivec.h` wrapper APIs.

Important symbols/configuration: Tests direct builtins like `__builtin_altivec_crypto_vpmsumb/h/w/d`, `vsbox`, `vpermxor`, `vcipher`, `vcipherlast`, `vncipher`, `vncipherlast`, `vshasigmaw`, `vshasigmad`; generic exposed names like `__builtin_crypto_*`; and overloaded wrapper macros/functions such as `vec_permxor`, `vec_sbox_be`, `vec_cipher_be`, `vec_pmsum_be`, `vec_shasigma_be`. Feature set is explicit: `+crypto +power8-vector +isa-v207-instructions`.

Dependencies: Requires `<altivec.h>` overload machinery, builtin dispatch by vector element type, and PowerPC crypto intrinsic lowering to `@llvm.ppc.altivec.crypto.*`.

Integration role: This file validates the whole user-facing surface from header wrappers down to LLVM intrinsics. It checks that overloaded APIs choose the right intrinsic based on vector element width and that BE-specific entry points use distinct `.be` intrinsics where required.

Risks: Some `_e` tests intentionally call `__builtin_crypto_vpmsumb` with wider element types and rely on overload resolution to select `vpmsumh/w/d`; that is subtle and brittle if header overloading changes. The test checks intrinsic names, not lane semantics or endian data interpretation.

Study notes: This is a good map of the crypto builtin API layers. Separate the raw `__builtin_altivec_*` namespace from the higher-level `__builtin_crypto_*` and `vec_*` wrappers; the file proves they converge to the same IR endpoints.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-deeply-compressed-weights.c`
Purpose: Exercises newer PowerPC future-vector builtins for decompression/unpack operations related to compressed weights and low-precision expansion.

Important symbols/configuration: Global vectors `vuca`/`vucb` feed wrappers like `vec_uncompresshn/ln/hb/lb/hh/lh`, `vec_unpack_hsn_to_byte`, `vec_unpack_lsn_to_byte`, `vec_unpack_int4_to_bf16`, `vec_unpack_int8_to_bf16`, `vec_unpack_int4_to_fp32`, and `vec_unpack_int8_to_fp32`. The checks expect exact intrinsic names such as `@llvm.ppc.altivec.vucmprhn` and `@llvm.ppc.altivec.vupkint4tobf16`, with immediate operands preserved.

Dependencies: Requires `<altivec.h>` plus target features `+future-vector +vsx +isa-future-instructions`. This is explicitly PowerPC-target registered and marked “AI Assisted.”

Integration role: The file validates Clang’s front-end exposure of emerging vector builtins and their lowering to dedicated LLVM intrinsics. Immediate arguments are part of the contract, so this is also guarding operand encoding choices.

Risks: The checks are generated at alloca-heavy `-O0` style IR, so they may be sensitive to frontend temporary handling. Immediate arguments like `2`, `1`, `5`, `3` are accepted here, but the file does not probe invalid ranges or semantic distinctions between format selectors.

Study notes: This is a pure intrinsic-mapping test for new ISA surface area. The naming pattern is informative: `vucmpr*` covers uncompress variants, while `vupk*` covers unpack into bf16/fp32 destinations encoded as vector byte-shaped IR values.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-dmf.c`
Purpose: Large CodeGen regression test for future PowerPC DMR/DMF and MMA-related builtins, covering matrix-like registers (`__dmr1024`, `__dmr2048`) and crypto/hash/pad helpers.

Important symbols/configuration: Tests `__builtin_mma_dmxvi8gerx4*` families, basic DMR ops (`dmsetdmrz`, `dmmr`, `dmxor`, `build_dmr`, `disassemble_dmr`), hash helpers (`dmsha2hash`, `dmsha3hash`, `dmsha256hash`, `dmsha512hash`, `dmsha3dw`, `dmcryshash`), and many `dmxxsha*pad` convenience builtins. The IR checks pin exact intrinsic names, preserved immediate selector encodings, alignment requirements (`128`/`256`), pointer attributes, and TBAA for `__vector_pair`, `__dmr1024`, `__dmr2048`, and plain char loads.

Dependencies: Requires `-target-cpu future` and backend support for these opaque register container types. AIX and ELF triples are checked separately because of function signature spelling differences.

Integration role: This file is a dense frontend-to-IR conformance suite for a large future-ISA builtin surface. It verifies both in-place mutation builtins that take register pointers and pure-producing builtins that return new wide values through stores.

Risks: The test is broad but mechanically checks IR text, so it is brittle to intrinsic renaming, metadata reshaping, or frontend attribute tuning. It does not validate legality of alternate immediate values beyond the chosen examples, and many source locals exist only to force loads/stores of opaque types.

Study notes: Group the builtins by pattern rather than by name volume: “gerx4” MMA-like accumulators, DMR construction/disassembly, SHA2/SHA3 transforms, and SHA-family padding helpers. Many convenience builtins are aliases over a smaller intrinsic set plus fixed immediate selector tuples.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fastmath.c`
Purpose: Ensures certain PowerPC fast-math helper builtins lower to ordinary LLVM FP ops marked `fast`.

Important symbols/configuration: `__builtin_ppc_recipdivf/d` become `fdiv fast`; `__builtin_ppc_rsqrtf/d` become `sqrt` calls with `fast` followed by reciprocal division. The test uses external vector globals for operands and checks that subsequent `fadd` is not marked `fast` unless implied by the builtin result usage.

Dependencies: Depends on vector types understood by the PowerPC target and builtin lowering that maps to generic LLVM math rather than PPC-specific intrinsics. Runs on pwr7/pwr8 plus AIX and 32-bit AIX triples.

Integration role: This file checks semantic lowering choices for builtins that encode an optimization contract rather than a unique hardware instruction. It protects the “fast math flags are present” aspect of IR generation.

Risks: It does not verify backend instruction selection or whether more aggressive reassociation occurs later. The absence/presence of `fast` on neighboring ops is encoded in the textual checks and may need updates if Clang’s FMF propagation changes.

Study notes: These builtins are about IR flags, not special PPC intrinsics. That makes the test useful for understanding where frontend semantics cross into generic LLVM optimization space.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fma.c`
Purpose: Verifies VSX fused multiply-add/subtract builtins map to the correct LLVM FMA or PPC-specific fnmsub forms.

Important symbols/configuration: `__builtin_vsx_xvmaddasp/adp` map to `@llvm.fma.*`; negative multiply-add variants are modeled as FMA plus `fneg`; subtract variants negate the addend before FMA; `xvnmsub*` map to `@llvm.ppc.fnmsub.*`. The globals are `volatile` to prevent optimization away of loads/stores.

Dependencies: Requires `+vsx` and PowerPC vector types represented via `vector_size`. Uses `FileCheck` against LLVM IR only.

Integration role: This is a core lowering test for VSX arithmetic builtins, specifically ensuring Clang chooses semantically correct IR building blocks for each sign/subtract variant.

Risks: Some variants are expressed via compositions (`fneg` plus `llvm.fma`) rather than dedicated intrinsics, so the test is sensitive to canonicalization changes. It also does not cover constrained FP behavior; that is handled separately in the strict-FP test.

Study notes: This file pairs naturally with `builtins-ppc-fpconstrained.c`: same builtin family, but here the concern is ordinary unconstrained lowering and sign handling.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-fpconstrained.c`
Purpose: Tests strict floating-point lowering for VSX builtins, comparing unconstrained IR, constrained IR under `-ffp-exception-behavior=strict`, and emitted assembly.

Important symbols/configuration: Covers vector sqrt, floor, round, rint, ceil, trunc, and FMA-family builtins. `CHECK-UNCONSTRAINED` expects generic LLVM ops like `@llvm.sqrt`, `@llvm.fma`; `CHECK-CONSTRAINED` expects `@llvm.experimental.constrained.*` with explicit rounding and exception metadata. Assembly checks verify mnemonics such as `xvsqrtsp`, `xvrdpip`, `xvmaddadp`; the `FIXME-CHECK` comments document that `xvnmaddasp` is not emitted directly in one strict-FP path.

Dependencies: Requires `+vsx`, PowerPC target registration, and strict-FP frontend mode. Also runs one 32-bit strict-FP emit-LLVM case with `-fexperimental-strict-floating-point`.

Integration role: This file protects Clang’s strict-FP contract for target-specific builtins, ensuring that exception behavior changes not just generic math but also builtin lowering and, indirectly, instruction selection expectations.

Risks: It is intentionally sensitive to backend codegen details in the assembly checks, including a known FIXME. Constrained lowering for negative multiply-add/subtract is implemented compositionally with `fneg`, so canonicalization differences can break textual expectations.

Study notes: The interesting distinction is that not every target builtin stays target-specific in IR; under strict FP many are rewritten into constrained generic operations plus sign transforms. The assembly section shows where backend matching is expected to reconstruct PPC mnemonics.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-htm.c`
Purpose: Positive and negative coverage for Hardware Transactional Memory builtins on PowerPC.

Important symbols/configuration: `test1` exercises transaction begin/end, abort/checkpoint/reclaim/resume/suspend/test, TEXASR/TFHAR/TFIAR getters and setters, plus condition-code abort variants like `tabortdc`, `tabortdci`, `tabortwc`, `tabortwci`. With `+htm`, each call must lower to the corresponding `@llvm.ppc.*` intrinsic. Without `+htm`, each builtin must produce a “needs target feature htm” error.

Dependencies: Requires PowerPC target registration and `+altivec +htm` for the positive path. The negative run uses `-emit-llvm-only` and checks diagnostics.

Integration role: This is the feature-gating and intrinsic-mapping test for the HTM builtin surface. It ensures the frontend does not accept HTM builtins unless the architectural feature is explicitly enabled.

Risks: Like other diagnostic tests, it is sensitive to error wording. It verifies intrinsic selection but not operand legality beyond simple constants and loaded values.

Study notes: The file is effectively a catalog of HTM builtins. The paired positive/negative structure makes it useful for tracing which frontend names correspond to which `llvm.ppc.*` intrinsics and which are pure feature-gated.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-int128.c`
Purpose: Verifies packing and unpacking between scalar 64-bit halves and PowerPC vector `__int128` lane representation, with endian-sensitive behavior.

Important symbols/configuration: `__builtin_pack_vector_int128` is expected to build a `<2 x i64>` with different insertion indices on big- vs little-endian, then bitcast to `<1 x i128>`. `__builtin_unpack_vector_int128(..., 0/1)` bitcasts back and extracts the correct lane index depending on endianness. `res_vslll` is declared as `vector signed __int128`.

Dependencies: Requires `+altivec +vsx`, Power8 target, `<altivec.h>`, and uses `-U__XL_COMPAT_ALTIVEC__` to avoid XL compatibility mode differences.

Integration role: This file guards ABI/layout-sensitive lowering for vectorized 128-bit integer support. Endianness is the key integration point because the logical “first half” maps to different i64 lane indices.

Risks: The test is narrowly structural and does not check signed arithmetic or multiple-lane vectors of `__int128`. Because it locks down exact bitcast/insertelement/extractelement form, IR canonicalization changes could require updates.

Study notes: This is a pure layout test. The important idea is that Clang models the value as `<1 x i128>` but constructs/deconstructs it through `<2 x i64>` with endian-specific lane numbering.
