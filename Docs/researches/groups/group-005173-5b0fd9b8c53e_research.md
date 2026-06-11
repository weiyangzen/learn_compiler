## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-vsx.c`
- Purpose: exhaustive CodeGen regression test for Clang’s PowerPC VSX/Altivec builtin lowering on both `powerpc64` and `powerpc64le`, using `FileCheck` to pin exact LLVM IR patterns.
- Important symbols: `test1()` is the main coverage bucket; globals provide every relevant vector/scalar shape; helper regressions include `xxpermdi_should_not_assert`, `xxsldwi_should_not_assert`, `test_vector_cpsgn_*`, `test_builtin_xvcpsgn*`, `test_recipdivd`, `test_rsqrtd`, and `test_p8overloads_backwards_compat`.
- Dependencies/config: requires `altivec.h`, `+altivec`, `+vsx`, `-flax-vector-conversions=none`, and explicit big-endian vs little-endian `CHECK`/`CHECK-LE` expectations; many checks target LLVM intrinsics such as `llvm.ppc.vsx.*`, `llvm.ppc.altivec.*`, math intrinsics, and raw IR ops like `bitcast`, `shufflevector`, `fneg`, `and/or/xor`.
- Integration role: validates semantic mapping for arithmetic, comparisons, predicates, permutes, loads/stores, endian-aware forms, conversions, splats, fused ops, shifts, reversals, and legacy overload compatibility; this is a front-end-to-IR contract test, not an execution test.
- Risks/study notes: very brittle by design because it checks exact lowering shapes; useful study anchors are the endian-sensitive permute/reverse cases, the many float/integer reinterpretation paths, and the “should_not_assert” regressions that guard against type-mismatch ICEs during shuffle-based lowering.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xl-xst.c`
- Purpose: verifies XL-compatible `vec_xl`/`vec_xst` lowering for multiple vector element types, mostly as plain unaligned byte-offset loads/stores in IR.
- Important symbols: `test1` through `test8` cover `short`, `int`, `long long`, `float`, and `double`; `test9` and `test10` add `vector signed/unsigned __int128` behind `__POWER8_VECTOR__`.
- Dependencies/config: uses `altivec.h`; runs on generic VSX and separately on little-endian Power8 with `CHECK-P8`; checks mostly expect `getelementptr i8` plus `load/store` with `align 1`, rather than target intrinsics.
- Integration role: confirms Clang’s builtin surface for XL compatibility accepts typed pointers and constant byte offsets while producing stable IR across signed/unsigned vector variants.
- Risks/study notes: these tests are intentionally repetitive because type coverage matters; the main thing to notice is that codegen is type-preserving in vector width but operationally just byte-addressed memory traffic.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-LoadReseve-StoreCond-64bit-only.c`
- Purpose: tests 64-bit-only XL-compatible reservation/store-conditional builtins `__ldarx` and `__stdcx`.
- Important symbols: `test_ldarx` expects inline asm `ldarx`; `test_stdcx` expects `llvm.ppc.stdcx`.
- Dependencies/config: 64-bit AIX/Linux triples must compile; 32-bit AIX must fail with the checked diagnostic.
- Integration role: locks down frontend gating and backend lowering for 64-bit reservation primitives.
- Risks/study notes: split between inline asm and LLVM intrinsic is important; this file checks both availability policy and emitted form.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-LoadReseve-StoreCond.c`
- Purpose: verifies non-64-bit-exclusive reservation/store-conditional XL-compatible builtins, especially POWER8-only byte/halfword forms.
- Important symbols: `test_lwarx`, `test_lharx`, `test_lbarx`, `test_stwcx`, `test_sthcx`, plus `*_intret` regression cases where smaller loads are returned as `int`.
- Dependencies/config: normal runs use `-target-cpu pwr8`; commented `RAUN` lines clearly intend negative checks for `pwr7` feature rejection on `lharx/lbarx/sthcx`.
- Integration role: ensures smaller-width reservation builtins lower correctly and that implicit return promotion does not break codegen.
- Risks/study notes: the typoed `RAUN` means the negative run lines are not active as shown here; the source still documents intended feature gating and past return-type issues.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cas.c`
- Purpose: tests XL-compatible compare-and-swap wrappers lowering to LLVM `cmpxchg`.
- Important symbols: `test_builtin_ppc_compare_and_swap` for 32-bit `int`, `test_builtin_ppc_compare_and_swaplp` for 64-bit `long`.
- Dependencies/config: Power8 64-bit Linux/Little-Endian test environment; checks expect `cmpxchg weak volatile ... monotonic monotonic`.
- Integration role: validates that XL builtins mutate the expected-value pointer and return success as `int`, matching classic compare-and-swap APIs.
- Risks/study notes: because the test uses stack locals, it focuses on IR shape rather than target instructions; note the old value is written back through the second pointer argument.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cipher.c`
- Purpose: checks Power8 crypto builtin lowering for AES and polynomial multiply operations.
- Important symbols: `__vcipher`, `__vcipherlast`, `__vncipher`, `__vncipherlast`, `__vpermxor`, `__vpmsumb`, `__vpmsumh`, `__vpmsumw`, `__vpmsumd`.
- Dependencies/config: Power8 on 32/64-bit Linux and AIX; no includes needed because vector syntax is built in.
- Integration role: confirms frontend names map to `llvm.ppc.altivec.crypto.*` intrinsics with correct vector return types and necessary bitcasts for AES ops returning `<2 x i64>`.
- Risks/study notes: the mixed intrinsic signatures are the main ABI detail here; AES helpers bitcast between `<2 x i64>` and `<16 x i8>`, while `vpermxor`/`vpmsum*` are already typed in element lanes.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-cmplx.c`
- Purpose: validates XL complex-constructor builtins `__cmplx`, `__cmplxf`, and `__cmplxl` across 32/64-bit, endian, and AIX/Linux ABI differences.
- Important symbols: `testcmplx`, `testcmplxf`, `test_xl_cmplxl`; checks focus on aggregate layout/return strategy rather than special math.
- Dependencies/config: multiple triples with distinct check prefixes (`64BIT`, `64BITLE`, `64BITAIX`, `32BIT`, `32BITLE`, `32BITAIX`).
- Integration role: this is ABI-sensitive frontend testing; it ensures complex values are materialized in the target’s expected aggregate form and calling convention.
- Risks/study notes: AIX differs materially in alignments and, for `long double _Complex`, the visible checked type is `{ double, double }` rather than `ppc_fp128` aggregate handling used elsewhere; study this file if investigating PPC complex ABI conventions.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-compare.c`
- Purpose: tests `__builtin_ppc_cmpb` lowering for 64-bit and 32-bit targets.
- Important symbols: single function `test_builtin_ppc_cmpb(long long, long long)`.
- Dependencies/config: 64-bit paths call `llvm.ppc.cmpb.i64...`; 32-bit path manually splits the `i64` into two halves and recombines two `cmpb.i32` results.
- Integration role: verifies frontend emulation strategy when the source language exposes a 64-bit operation but the target is only 32-bit.
- Risks/study notes: this is a good example of target-width adaptation entirely in IR; correctness depends on ordering of low/high recombination.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-conversionfunc.c`
- Purpose: maps XL names and `__builtin_ppc_*` names for scalar FP conversion instructions to the same LLVM PPC intrinsics.
- Important symbols: pairs like `test_fcfid`/`test_xl_fcfid`, `test_fctid`/`test_xl_fctid`, `test_fctiwz`/`test_xl_fctiwz`, etc.
- Dependencies/config: uses external `double da`; runs at `-O2` on Linux and AIX, 32/64-bit.
- Integration role: ensures aliasing between XL-compat spellings and builtin spellings stays exact.
- Risks/study notes: despite function names implying integer conversion semantics, the checked IR interface is still `double -> double` PPC intrinsic form, reflecting how these instructions encode through FP register values.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-darn.c`
- Purpose: tests Power9 random-number builtins.
- Important symbols: `testdarn`, `testdarn_raw` under `__PPC64__`, and `testdarn_32` for all modes.
- Dependencies/config: Power9-only; 64-bit checks use `llvm.ppc.darn` and `llvm.ppc.darnraw`, while both 32/64-bit use `llvm.ppc.darn32`.
- Integration role: combines feature gating with width gating; confirms only `darn_32` is usable on 32-bit targets.
- Risks/study notes: the preprocessor gate is part of the test contract here, not just the run lines.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-expect.c`
- Purpose: checks `__builtin_expect` on `long` chooses width-correct `llvm.expect`.
- Important symbols: single function `testbuiltin_expect(long expression)`.
- Dependencies/config: `-O1 -disable-llvm-passes` to preserve the explicit `llvm.expect` call; 64-bit expects `i64`, 32-bit expects `i32`.
- Integration role: generic builtin test, but PPC target width determines the intrinsic signature and final return type shaping.
- Risks/study notes: useful for understanding how frontend canonicalizes branch prediction hints before later optimization passes erase them.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fetch.c`
- Purpose: verifies XL fetch-and-op builtins lower to LLVM `atomicrmw`.
- Important symbols: add/and/or/swap variants for 32-bit and `long` (`*lp`) forms, e.g. `__fetch_and_add`, `__fetch_and_swaplp`.
- Dependencies/config: Power8 64-bit Linux/Little-Endian.
- Integration role: confirms old XL atomic APIs map onto modern IR atomics with `monotonic` ordering and size-appropriate element types.
- Risks/study notes: these functions ignore the return value of `atomicrmw`; the test is about side-effecting lowering, not API ergonomics.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fnabs.c`
- Purpose: tests scalar negative-absolute builtins.
- Important symbols: `test_fnabs` for `double` and `test_fnabss` for `float`.
- Dependencies/config: broad CPU/triple coverage from Power6 upward; checks expect `llvm.ppc.fnabs`/`llvm.ppc.fnabss`.
- Integration role: guards stable lowering of older XL scalar FP helpers across generations.
- Risks/study notes: very small file, but useful as a sanity check for PPC-specific scalar math intrinsics distinct from generic `fabs` plus `fneg`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-fp.c`
- Purpose: maps a large family of XL scalar FP helper names and builtin spellings onto generic math intrinsics or PPC intrinsics.
- Important symbols: rounding family `__fric/__frim/__frin/__frip/__friz` and `*s` forms, `__fsel/__fsels`, `__frsqrte/__frsqrtes`, `__fsqrt/__fsqrts`, plus matching `__builtin_ppc_*` wrappers.
- Dependencies/config: external scalar globals; Linux LE Power8 and AIX Power7 coverage.
- Integration role: ensures PPC frontend exposes XL naming without inventing distinct semantics; many lower directly to generic LLVM math intrinsics.
- Risks/study notes: the file shows where lowering stays target-neutral (`ceil`, `floor`, `round`, `trunc`, `sqrt`) versus PPC-specific (`fsel`, reciprocal-sqrt estimate).

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-load-store-reversed-64bit-only.c`
- Purpose: tests 64-bit-only reversed-endian scalar load/store builtins.
- Important symbols: `test_builtin_ppc_store8r` and `test_builtin_ppc_load8r`.
- Dependencies/config: 64-bit Linux/AIX positive runs; 32-bit AIX negative diagnostics.
- Integration role: validates frontend gating and mapping to `llvm.ppc.store8r` / `llvm.ppc.load8r`.
- Risks/study notes: these are scalar byte-reversal helpers, distinct from the vector reversed-load/store tests elsewhere.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-load-store-reversed.c`
- Purpose: covers 16-bit and 32-bit reversed-endian scalar load/store builtins on 32-bit and 64-bit PPC.
- Important symbols: `test_builtin_ppc_store2r`, `store4r`, `load2r`, `load4r`.
- Dependencies/config: separate `CHECK` and `CHECK-32B`; notable difference is pointer alignment in globals on 32-bit vs 64-bit.
- Integration role: locks down zero-extension/truncation around 16-bit operations and direct intrinsic use for 32-bit operations.
- Risks/study notes: for `store2r`/`load2r` the frontend explicitly widens/narrows around the intrinsic’s `i32` interface.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-macros.c`
- Purpose: broad XL-compat macro/builtin surface test covering scalar helpers, allocation, fused ops, cache hints, memcpy/memset-style wrappers, FPSCR helpers, and a few 64-bit-only arithmetic ops.
- Important symbols: `__abs/__labs/__llabs`, `__alloca`, `__bpermd`, `__divde/__divdeu/__divwe/__divweu`, `__fmadd/__fmadds`, `__alignx`, `bcopy`, `bzero`, `__dcbf`, `__readflm`, `__setflm`, `__setrnd`.
- Dependencies/config: manual `size_t` typedef and declarations for `bcopy`/`bzero`; split 32/64-bit checks.
- Integration role: acts as a compatibility umbrella ensuring many legacy PPC/XL spellings still lower to modern LLVM intrinsics or libc-style IR.
- Risks/study notes: several items are generic rather than PPC-only (`alloca`, memmove/memset, `llvm.abs`, `llvm.fma`); the mixed scope is intentional because XL exposes them through macro-style builtins.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-math.c`
- Purpose: tests miscellaneous PPC math/control-register builtins, mainly FPSCR mutation and PPC fused/estimate ops.
- Important symbols: `__mtfsb0`, `__mtfsb1`, `__mtfsf`, `__mtfsfi`, `__fmsub/__fmsubs`, `__fnmadd/__fnmadds`, `__fnmsub/__fnmsubs`, `__fre/__fres`.
- Dependencies/config: runs on Linux/AIX, 32/64-bit.
- Integration role: verifies PPC-specific scalar operations lower to the correct `llvm.ppc.*` intrinsics and that integer-to-double adaptation for `mtfsf` is preserved.
- Risks/study notes: unlike many other files, this one keeps stack allocas visible in checks; it is more about exact frontend IR than optimized canonical form.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-move-tofrom-regs.c`
- Purpose: validates special-register move builtins.
- Important symbols: `__mftbu`, `__mfmsr`, `__mtmsr`, `__mfspr`, `__mtspr`.
- Dependencies/config: optimized builds across Linux/AIX; `test_mtmsr` has separate 32-bit check due to width conversion differences.
- Integration role: ties XL-compatible APIs to privileged/special-register LLVM intrinsics with correct width/signature selection.
- Risks/study notes: `mfmsr` returns `unsigned long` but the visible intrinsic in the check is `i32`; ABI widening happens around it.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-multiply-64bit-only.c`
- Purpose: checks 64-bit-only high-half multiply builtins.
- Important symbols: `test_builtin_ppc_mulhd` and `test_builtin_ppc_mulhdu`.
- Dependencies/config: 64-bit Linux/AIX positive runs; 32-bit AIX must reject them.
- Integration role: enforces frontend gating and mapping to `llvm.ppc.mulhd` / `llvm.ppc.mulhdu`.
- Risks/study notes: simple file, but these operations are often overflow-sensitive, so exact intrinsic mapping matters.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-multiply.c`
- Purpose: tests 32-bit high-half multiply builtins.
- Important symbols: `test_builtin_ppc_mulhw`, `test_builtin_ppc_mulhwu`.
- Dependencies/config: Linux/AIX, 32/64-bit.
- Integration role: ensures signed and unsigned variants map to distinct PPC intrinsics.
- Risks/study notes: unlike the 64-bit version, no availability gating is tested here.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-popcnt.c`
- Purpose: covers parity, popcount, count-leading-zeros, and count-trailing-zeros XL helpers.
- Important symbols: `__builtin_ppc_poppar4/8`, `__cntlz4/8`, `__cnttz4/8`, `__popcnt4/8`.
- Dependencies/config: 32/64-bit Linux/AIX; external `ui` and `ull`.
- Integration role: confirms these helpers are expressed via generic LLVM bit-count intrinsics and small post-processing (`and 1`, truncation).
- Risks/study notes: parity helpers are not dedicated intrinsics here; they are synthesized from `ctpop` and masking.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-prefetch.c`
- Purpose: tests prefetch/cache-touch XL helpers specific to store-touch and touch-transient forms.
- Important symbols: `__dcbtstt` and `__dcbtt`.
- Dependencies/config: optimized builds on Linux/AIX.
- Integration role: ensures names map to `llvm.ppc.dcbtstt` and `llvm.ppc.dcbtt`.
- Risks/study notes: the second function is named `test_dcbtt` but comment label says `@test_dcbt`; the check body still makes intent clear.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr8.c`
- Purpose: feature-gating test for Power8-only XL-compatible builtins.
- Important symbols: `__icbt`, `__builtin_ppc_icbt`, `__builtin_ppc_stbcx`, `__builtin_vsx_ldrmb`, `__builtin_vsx_strmb`.
- Dependencies/config: positive runs on `-target-cpu pwr8`; negative runs on `pwr7` with `CHECK-NOPWR8`.
- Integration role: verifies both successful lowering and precise diagnostics when `isa-v207-instructions` or Power8 vector support is absent.
- Risks/study notes: this file is more about availability policy than IR detail, except for `stbcx` which checks the exact intrinsic call.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr9-64bit.c`
- Purpose: tests 64-bit-only Power9 XL-compatible builtins and their feature gating.
- Important symbols: `__builtin_ppc_cmpeqb`, `setb`, `maddhd`, `maddhdu`, `maddld`, `__extract_sig`, `__insert_exp`, `__builtin_ppc_addex`.
- Dependencies/config: positive runs on `pwr9` 64-bit triples; negative checks for 32-bit and for `pwr8`.
- Integration role: combines availability validation with lowering to `llvm.ppc.*` Power9 intrinsics.
- Risks/study notes: `extract_sig`/`insert_exp` need `power9-vector`, while arithmetic forms need `isa-v30-instructions`; the file distinguishes those feature classes explicitly.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-pwr9.c`
- Purpose: tests non-64-bit-exclusive Power9 builtins.
- Important symbols: `__builtin_ppc_cmprb` and `__extract_exp`.
- Dependencies/config: positive runs on `pwr9`; negative runs on `pwr8`.
- Integration role: validates byte-range compare and exponent extraction lowering to `llvm.ppc.cmprb` and `llvm.ppc.extract.exp`.
- Risks/study notes: `cmprb` is checked twice with different mode constants (`0` and `1`), so the file also guards operand-order/immediate handling.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-rotate.c`
- Purpose: tests rotate/mask/insert builtins and higher-level rotate helpers.
- Important symbols: 64-bit `__builtin_ppc_rldimi`, 32-bit `__builtin_ppc_rlwimi`, `__builtin_ppc_rlwnm`, plus `__rotatel4`, `__rotatel8`, `__rdlam`.
- Dependencies/config: separate PPC64 and generic checks; external scalar globals provide operands.
- Integration role: verifies constant-mask immediates flow into PPC intrinsics and that plain rotate helpers use generic `llvm.fshl`.
- Risks/study notes: comments document the exact mask constants and complements; `rdlam` demonstrates rotate-then-mask lowering rather than a dedicated target intrinsic.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-stfiw.c`
- Purpose: checks `stfiw` builtin aliases.
- Important symbols: `test_stfiw` and `test_xl_stfiw`.
- Dependencies/config: Linux/AIX, 32/64-bit optimized.
- Integration role: ensures both builtin spellings map to `llvm.ppc.stfiw`.
- Risks/study notes: tiny alias-equivalence test; pointer parameter is `const int *`, so the builtin is modeled as a store to pointed memory despite const qualification in C source.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-swdiv.c`
- Purpose: verifies software-division helper builtins lower to ordinary floating division and inherit fast-math flags when enabled.
- Important symbols: `__swdiv`, `__swdivs`, `__builtin_ppc_swdiv`, `__builtin_ppc_swdivs`.
- Dependencies/config: normal runs plus `-ffast-math -ffp-contract=fast` `CHECK-OFAST`.
- Integration role: shows these helpers are frontend aliases, not special PPC intrinsics.
- Risks/study notes: the only semantic distinction checked is whether `fdiv` gets the `fast` flag under aggressive FP options.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-swdiv_nochk.c`
- Purpose: tests “nochk” division helpers, which always lower to `fdiv fast`.
- Important symbols: `__swdiv_nochk`, `__swdivs_nochk` and builtin-spelling equivalents; extra functions add a subsequent `fadd` to verify fast flags do not automatically propagate to later ops in checked IR.
- Dependencies/config: 64-bit Linux and AIX.
- Integration role: documents the contract difference from plain `swdiv`: these builtins force unchecked/fast division semantics at the call site.
- Risks/study notes: important if debugging FP-mode behavior, because the file proves the fast flag is attached on the division itself even without global fast-math options.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-sync.c`
- Purpose: broad PPC synchronization/cache-control builtin test, including XL and `__builtin_ppc_*` spellings.
- Important symbols: `__popcntb`, `__eieio`, `__iospace_eieio`, `__isync`, `__lwsync`, `__iospace_lwsync`, `__sync`, `__iospace_sync`, `__dcbfl`, `__dcbflp`, `__dcbst`, `__dcbt`, `__dcbtst`, `__dcbz`, `__fence`.
- Dependencies/config: 32/64-bit runs with distinct `CHECK-32`; pointer alignment differs by ABI width.
- Integration role: ensures memory-order/cache builtins stay mapped to the correct PPC intrinsics and that XL aliases match builtin spellings.
- Risks/study notes: `popcntb` is width-sensitive and uses different intrinsic overloads on 32-bit vs 64-bit; most others are pure side-effect intrinsics.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-test.c`
- Purpose: tests Power9 exponent-compare and data-classification builtins plus missing-feature diagnostics.
- Important symbols: `__builtin_ppc_compare_exp_uo/lt/gt/eq`, `__builtin_ppc_test_data_class`, and XL aliases `__compare_exp_*`, `__test_data_class`.
- Dependencies/config: positive `pwr9` runs; negative runs for non-Power9 and for `-vsx`.
- Integration role: validates frontend routing to `llvm.ppc.compare.exp.*` and `llvm.ppc.test.data.class.*` plus precise feature requirement reporting.
- Risks/study notes: this file is diagnostic-heavy; it is especially useful for understanding that these builtins require both `isa-v30-instructions` and `vsx`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-trap-64bit-only.c`
- Purpose: tests 64-bit-only trap builtins.
- Important symbols: `__tdw`, `__builtin_ppc_tdw`, `__builtin_ppc_trapd`, `__trapd`.
- Dependencies/config: 64-bit Linux/AIX positives, 32-bit AIX negative diagnostics.
- Integration role: confirms correct mapping to `llvm.ppc.tdw` and `llvm.ppc.trapd` and enforces width gating.
- Risks/study notes: `trapd` takes a `double` source but the checked intrinsic consumes an integer form after conversion in surrounding IR.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-xlcompat-trap.c`
- Purpose: tests non-64-bit-exclusive trap builtins.
- Important symbols: `__builtin_ppc_tw`, `__tw`, `__builtin_ppc_trap`, `__trap`.
- Dependencies/config: Linux/AIX, 32/64-bit optimized.
- Integration role: verifies XL and builtin spellings lower to `llvm.ppc.tw` and `llvm.ppc.trap`.
- Risks/study notes: minimal file, primarily alias-equivalence plus immediate operand preservation for `tw`.
