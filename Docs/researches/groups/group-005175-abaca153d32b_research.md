## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-x86gprintrin.c`
Purpose: CodeGen test for mapping x86 BMI/BMI2 GPR intrinsics from `<x86gprintrin.h>` onto PowerPC IR expansions when `NO_WARN_X86_INTRINSICS` is enabled.

Important symbols/configuration: `test_bmiintrin`, `test_bmi2intrin`; runs cover ppc64/ppc64le on Linux, FreeBSD, AIX, plus a C++ syntax-only pass. Checks assert `available_externally` wrapper emission and specific IR patterns such as `llvm.cttz`, `llvm.ctpop`, `llvm.ctlz`, shifts, masks, and `llvm.ppc.bpermd`.

Dependencies: Clang intrinsic headers, LLVM IR intrinsics, PowerPC backend registration, `FileCheck`, `llvm-cxxfilt`.

Integration role: Guards Clang’s cross-target intrinsic compatibility layer, especially inline-header lowering for x86 bit-manipulation APIs on PPC.

Risks: Very pattern-sensitive; backend or header refactors can break checks without changing semantics. `_pext_u64` has separate constant/non-constant paths, so optimizer behavior or constant-folding changes are especially relevant.

Study notes: 32-bit helpers often delegate to 64-bit helpers via zext/trunc. Alias forms (`_blsi_u32` vs `__blsi_u32`) are explicitly tested as wrappers, not independent implementations.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc-xmmintrin.c`
Purpose: Large SSE/XMM compatibility test ensuring `<xmmintrin.h>` intrinsic wrappers lower to PowerPC vector/VSX/Altivec operations.

Important symbols/configuration: Many `test_*` functions cover arithmetic, comparisons, conversions, loads/stores, shuffles, moves, masks, reciprocals, sqrt, transpose, fences, and prefetch. Runs span ppc64/ppc64le Linux/FreeBSD/AIX, `pwr8` and `pwr10`, C and C++ syntax. Endianness-specific selector tables `_mm_shuffle_pi16.__permute_selectors` and `_mm_shuffle_ps.__permute_selectors` are checked.

Dependencies: `<xmmintrin.h>`, Altivec/VSX builtins like `vec_sel`, `vec_perm`, `vec_splat`, PPC intrinsics such as `llvm.ppc.altivec.vcfsx`, `llvm.ppc.bpermd`, `vec_extractm`, and inline asm for some scalar conversions.

Integration role: Validates Clang’s x86-on-PPC intrinsic emulation layer and ABI-sensitive vector codegen, including scalar-lane preservation semantics and endian-aware shuffle behavior.

Risks: Extremely brittle to helper naming, intrinsic selection, and IR shape. Scalar `*_ss` variants depend on lane-splat/select idioms; endian and CPU-feature differences (`pwr10` fast paths) are intentionally observable.

Study notes: The file is best read by category: lane-preserving scalar ops, full-vector ops, integer MMX-style 64-bit pack/unpack ops, and special ABI/endianness cases. It shows how many x86 intrinsics are header-level compositions rather than target-native instructions.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc32-and-aix-struct-return.c`
Purpose: ABI test for small-struct return conventions on 32-bit PowerPC, contrasting AIX-style sret with SVR4 integer return packing.

Important symbols/configuration: Structs `Zero` through `Nine` deliberately vary size/alignment. Runs cover FreeBSD, AIX, Linux, NetBSD, OpenBSD, plus `-maix-struct-return` and `-msvr4-struct-return`.

Dependencies: `clang_cc1`, IR signature checking via `FileCheck`.

Integration role: Ensures front-end ABI classification matches target default and explicit override flags.

Risks: Small aggregate classification is ABI-sensitive and easy to regress if target defaults change. `Four` explicitly documents that a float-containing struct returns as `i32`, not `float`, under SVR4.

Study notes: Boundary is visible at 8 bytes: `ret8` still scalar-packed, `ret9` falls back to sret even under SVR4.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc32-dwarf.c`
Purpose: Tests PowerPC32 lowering of DWARF builtins that initialize a register-size table and report the stack-pointer column.

Important symbols/configuration: `dwarf_reg_size_table[1024]`, `__builtin_init_dwarf_reg_size_table`, `__builtin_dwarf_sp_column`. Runs for AIX and generic PPC32.

Dependencies: Front-end builtin lowering only; no headers.

Integration role: Locks down emitted table contents for unwind/debug metadata support.

Risks: Very long sequential `store` checks are sensitive to target register-set layout changes. The `PPC32` suffix lines show architecture-specific tail entries.

Study notes: The table captures register widths by DWARF register number: many GPR/FPR entries are 4 or 8 bytes, then vector-related entries expand to 16-byte slots.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-abi-override-datalayout.c`
Purpose: Minimal regression test that overriding the ABI to ELFv2 changes the LLVM datalayout string on big-endian `powerpc64-unknown-linux-gnu`.

Important symbols/configuration: Single `RUN` line with `-target-abi elfv2`; one `CHECK` on `target datalayout`.

Dependencies: Target ABI selection in Clang front end.

Integration role: Prevents silent reuse of the default ELFv1 layout when ELFv2 is requested.

Risks: Narrow check but high leverage: datalayout drift affects ABI, alignment, and IR interoperability.

Study notes: This file tests metadata/configuration output only, not any function signature.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-align-struct.c`
Purpose: Tests how ppc64 ABI handles aligned structs in fixed parameters and varargs.

Important symbols/configuration: `test1`–`test9` cover direct parameter passing for naturally aligned, 16-byte, and 32-byte aligned structs, plus char/complex-char cases. `test*va` functions verify `va_arg` pointer advancement, alignment masking via `llvm.ptrmask`, and memcpy-based extraction.

Dependencies: `<stdarg.h>`, Altivec type `vector int`, LLVM intrinsics `llvm.memcpy`, `llvm.ptrmask`.

Integration role: Encodes ABI rules for aggregate coercion, byval fallback, runtime realignment, and varargs slot handling.

Risks: Alignment-sensitive and architecture-specific. `test7` explicitly requires runtime realignment because incoming byval alignment is only 16 while the destination type is 32.

Study notes: Small aligned structs may be coerced to `[N x i128]`; large ones stay byval. Varargs retrieval rules differ sharply between ordinary 8-byte slots and 16-byte-aligned aggregates.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-complex-parms.c`
Purpose: Verifies PowerPC64 parameter ABI for `_Complex` scalar types, including IBM and IEEE quad variants.

Important symbols/configuration: `foo_*` functions accept `_Complex` values and extract the real part; `bar_*` functions materialize complex literals and call them. `TEST_F128` gates `__float128` coverage.

Dependencies: Complex builtins/operators, declarations `crealf`, `creal`, `creall`, optionally `crealf128`.

Integration role: Confirms that complex parameters are flattened into two scalar arguments of the element type in IR.

Risks: Type spelling and target long-double mode matter. IBM long double and `__ibm128` intentionally share `ppc_fp128` handling here.

Study notes: Caller-side tests are as important as callee signatures: they show literal construction in temporary `{T,T}` aggregates before argument extraction.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-complex-return.c`
Purpose: Companion to `ppc64-complex-parms.c`, checking return ABI for `_Complex` values.

Important symbols/configuration: `foo_*` returns the argument unchanged; `bar_*` calls `foo_*` and extracts the real part. `TEST_F128` adds IEEE quad coverage.

Dependencies: Complex types and corresponding real-part library declarations.

Integration role: Ensures complex returns lower as LLVM aggregate returns `{T,T}` rather than hidden sret or packed scalars.

Risks: Any ABI shift for long double / `__float128` would surface here first. Checks rely on `extractvalue` from returned aggregate.

Study notes: This is a clean reference for how Clang models complex returns in IR across integer, float, and PPC-specific extended FP types.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-dwarf.c`
Purpose: 64-bit analogue of `ppc32-dwarf.c`, validating DWARF register-size table initialization and SP column.

Important symbols/configuration: Same builtin pair; checks expect 8-byte sizing for many entries that were 4-byte on PPC32, plus 16-byte vector-related slots.

Dependencies: Builtin lowering and target register metadata.

Integration role: Protects unwinder/debug ABI expectations for ppc64.

Risks: Long literal-store sequence is brittle but intentional. `PPC64` suffix lines capture extra 64-bit-only register slots.

Study notes: Comparing this with the 32-bit file is useful for seeing which DWARF registers grow with word size and which remain fixed-width.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-elf-abi.c`
Purpose: Tests front-end ABI selection differences between ELFv1 and ELFv2 for small homogeneous float aggregates.

Important symbols/configuration: `struct fab` and `func_fab`; runs cover ppc64 big-endian default/forced ELFv1/ELFv2 and ppc64le default/forced overrides.

Dependencies: ABI selection logic only.

Integration role: Confirms that ELFv1 uses sret plus coerced input, while ELFv2 returns/passes `[2 x float]` directly.

Risks: Small aggregate ABI classification is a common regression point during target default changes.

Study notes: This is a minimal, high-signal test for the practical user-visible difference between ELFv1 and ELFv2.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-extend.c`
Purpose: Checks sign/zero extension attributes on ppc64 integer parameters and returns.

Important symbols/configuration: `f1`/`f2` test `signext` vs `zeroext` on `int`/`unsigned int` params; `f3`/`f4` do the same for returns.

Dependencies: None beyond target ABI lowering.

Integration role: Guards IR ABI attributes that matter for interop and call lowering.

Risks: Small file, but extension attributes are easy to drop during refactors and can cause ABI mismatches.

Study notes: This is purely about function signature annotations, not body code.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-f128-builtins.c`
Purpose: Verifies builtin libc/libm entrypoint rewriting for PowerPC64 long-double mode differences.

Important symbols/configuration: `test_printf`, `test_vsnprintf`, `test_scanf`, `test_nexttoward`, etc. Runs compare default IBM long double (`PPC128`) with `-mabi=ieeelongdouble` (`IEEE128`).

Dependencies: Builtin function lowering, libc symbol naming conventions like `__printfieee128`, `__snprintfieee128`, `__nexttowardieee128`.

Integration role: Ensures Clang chooses the ABI-correct runtime symbol when `long double` changes representation.

Risks: Symbol spelling is platform/GLIBC-specific. The test is about front-end call target selection, not library availability.

Study notes: `nexttowardl` is called out separately because glibc gives it special treatment compared with stdio-family renaming.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-inline-asm.c`
Purpose: Tests PPC64 inline-asm constraint lowering and operand formatting in LLVM IR.

Important symbols/configuration: Constraint families `wc`, `ww`, `ws`, and memory constraint `Z`; `%x` and `%y` operand modifiers; functions `test_wc_*`, `test_fmaxf`, `test_fmax`, `testZ`, `testZwOff`.

Dependencies: Inline asm lowering, PPC operand printers.

Integration role: Protects front-end mapping from GCC-style PPC asm constraints to LLVM asm strings and operand types.

Risks: Constraint semantics are target-specific and easy to regress in selection or printing. `testZwOff` also checks address expression materialization before asm use.

Study notes: `wc` is interesting because it is exercised with `_Bool`, `int`, and `unsigned char`, showing type-preserving IR call signatures.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-long-double.cpp`
Purpose: Validates PowerPC64 long-double mode selection in C++: storage type, mangling, and predefined macros.

Important symbols/configuration: Runs cover musl default FP64, GNU + `-mlong-double-64`, IEEE quad via `-mabi=ieeelongdouble`, and IBM quad default. Checks examine global type of `x`, `sizeof(x)`, mangled name of `foo`, and macro definitions like `__LONG_DOUBLE_IEEE128__`.

Dependencies: C++ mangling, target ABI mode flags, preprocessor macro emission.

Integration role: Ensures language-visible long-double mode changes are consistent across IR and front-end defines.

Risks: Mangled names differ by type identity, so any type-model change breaks ABI. musl’s default requires special coverage because it differs from GNU.

Study notes: This file is a compact map of the three distinct long-double modes on PPC64: 64-bit double, IEEE fp128, and IBM `ppc_fp128`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-soft-float.c`
Purpose: Tests ppc64 soft-float ABI handling for scalar FP and homogeneous float aggregates.

Important symbols/configuration: `func_p1`–`func_p3` cover scalar FP. `func_f1`–`func_f9`, `func_fab`, `func_fabc`, `func_f2a2b` cover HFA-like structs under `-msoft-float -mfloat-abi soft`, with separate BE/LE expectations. `call_*` functions verify caller-side marshaling.

Dependencies: ABI lowering only; uses `llvm.memcpy` for nontrivial aggregate coercions.

Integration role: Ensures soft-float disables hardware-FP calling convention assumptions while still applying target aggregate packing rules.

Risks: Endianness meaningfully changes return strategy for small float aggregates. Caller-side memcpy/load patterns are sensitive to optimizer and ABI classification.

Study notes: LE can still return some small aggregates in integer registers; BE more often uses sret for the same shapes in this test suite.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-struct-onefloat.c`
Purpose: Checks ABI coercion for structs and nested structs containing exactly one float or double.

Important symbols/configuration: `Sf`, `Sd`, `SSf`, `SSd`; `bar` receives them, `foo` builds and passes them.

Dependencies: None beyond aggregate ABI lowering.

Integration role: Guards the “single FP member passed in FP register/inreg” behavior, even through one level of nesting.

Risks: Nested-wrapper classification can regress if flattening rules change.

Study notes: The callee stores `*.coerce` scalars back into stack allocas, making the coercion model explicit.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-struct-onevect.c`
Purpose: Minimal ABI test for a struct containing one 128-bit vector.

Important symbols/configuration: `typedef float v4sf __attribute__((vector_size (16)));`, `struct s { v4sf v; };`, function `foo`.

Dependencies: Vector type lowering.

Integration role: Verifies that the struct is passed/returned directly as `<4 x float> inreg returned`, not by pointer.

Risks: Small but ABI-critical for vector wrappers.

Study notes: This is the vector analogue of the single-float wrapper test.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-varargs-complex.c`
Purpose: Tests big-endian/AIX-style ppc64 vararg extraction of small `_Complex` types.

Important symbols/configuration: `testva` uses `va_arg` for `_Complex int`, `_Complex short`, `_Complex char`, `_Complex float`; checks inspect byte offsets inside 16-byte vararg slots.

Dependencies: `<stdarg.h>`, varargs lowering.

Integration role: Locks down endianness-sensitive slot layout for complex varargs.

Risks: Offsets like `+4/+12`, `+6/+14`, `+7/+15` are subtle ABI details and easy to break if va_list modeling changes.

Study notes: Each complex value occupies a 16-byte slot, but the real/imag parts are loaded from right-justified subfields under this ABI.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64-vector.c`
Purpose: Tests parameter/return ABI for PPC64 vector types of varying widths, including non-Altivec-sized vectors.

Important symbols/configuration: Typedefs `v2i16` through `v16i16`; `struct v16i16`. Functions `test_v*` and `test_struct_v16i16`.

Dependencies: `vector_size` attribute, sret/byval lowering.

Integration role: Defines when vectors are scalar-coerced (`i32`, `i64`), passed as LLVM vector types, or forced to sret/by-pointer for 32-byte objects.

Risks: Large-vector handling is ABI-sensitive. Plain `v16i16` and `struct v16i16` are treated differently, which is easy to overlook.

Study notes: The struct wrapper of a 32-byte vector is coerced as `[2 x i128]`, while the raw 32-byte vector uses sret plus pointer input.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-aggregates.c`
Purpose: Broad ppc64le ABI test for homogeneous float aggregates, homogeneous vector aggregates, non-power-of-two vector aggregates, and small aggregate returns.

Important symbols/configuration: `func_f1`–`func_f9`, `func_v1`–`func_v9`, `func_v3f1`–`func_v3f9`, plus callers and small-return functions `ret_s1`–`ret_s17`.

Dependencies: Altivec enabled; uses `llvm.memcpy` for oversized cases.

Integration role: Encodes ELFv2 little-endian aggregate ABI rules: direct array-valued returns up to size/count limits, then sret/byval fallback.

Risks: Very broad surface area. Non-power-of-two vector aggregates (`float3`) are explicitly a Clang extension, so behavior here is implementation-defined but important.

Study notes: Good reference for PPC64LE homogeneous aggregate thresholds: up to 8 members direct, 9th member triggers sret. Small byte-array returns are scalar-packed through 16 bytes, then switch to sret at 17.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-f128Aggregates.c`
Purpose: ppc64le ABI test for homogeneous `__float128` aggregates on PWR9 with `+float128`.

Important symbols/configuration: `func_f1`–`func_f9`, `func_fab`, `func_fabc`, `func_f2a2b`, plus caller checks.

Dependencies: `__float128`, `+float128`, target CPU `pwr9`.

Integration role: Extends homogeneous aggregate ABI coverage from `float` to IEEE quad FP.

Risks: Uses direct `[N x fp128]` returns up to 8 elements, then byval/sret at 9; any ABI rule change here would affect interoperable libraries.

Study notes: The caller checks show direct loads of aggregate arrays from globals, not scalar decomposition.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-varargs-complex.c`
Purpose: Little-endian companion to `ppc64-varargs-complex.c`, testing vararg extraction of small complex types.

Important symbols/configuration: Same `testva` cases, but offsets are `0/+8` inside each 16-byte slot rather than right-justified BE offsets.

Dependencies: `<stdarg.h>` and target varargs ABI.

Integration role: Captures endian-specific va_arg layout for complex numbers.

Risks: Easy to regress by sharing logic with BE path. Alignment is still 8, but load offsets differ materially.

Study notes: Comparing this file with the BE version is the clearest way to understand PPC64 vararg slot endianness effects.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/ppc64le-varargs-f128.c`
Purpose: Tests varargs extraction of `__float128`, `long double`, and `struct{long double}` on ppc64le, including OpenMP host/device mismatch scenarios.

Important symbols/configuration: `omp`, `f128`, `long_double`, `long_double_struct`; `OMP-TARGET` vs `OMP-HOST`, `IEEE` vs `IBM` check prefixes. `ldbl128_s` wraps a long double.

Dependencies: `<stdarg.h>`, `+float128`, `-mabi=ieeelongdouble`, OpenMP offloading host IR file plumbing, `llvm.ptrmask`, `llvm.memcpy`.

Integration role: Ensures vararg extraction honors the active long-double ABI and that target-device code can differ from host code when offloading.

Risks: High ABI complexity: same source must lower differently for IBM `ppc_fp128` and IEEE `fp128`, and differently again inside OpenMP target regions.

Study notes: Struct-wrapped long double is copied out with aligned `memcpy`, while scalar long double is loaded directly after 16-byte alignment in IEEE mode.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/quadword-atomics.c`
Purpose: Verifies 16-byte atomic lowering on PPC64 and feature-dependent lock-free reporting.

Important symbols/configuration: `Q`, `AtomicQ`, `int128_t`; functions `test_load`, `test_store`, `test_add`, `test_xchg`, `test_cmpxchg`, `test_cmpxchg_weak`, `is_lock_free`. Runs vary target CPU and `-mabi=quadword-atomics`.

Dependencies: C11 atomics, i128 IR atomics, optional runtime helper `__atomic_is_lock_free`.

Integration role: Confirms that quadword atomics use native `i128` atomic IR operations and that lock-free queries depend on target/ABI support.

Risks: Hardware capability and ABI flag both matter; AIX needs explicit `-mabi=quadword-atomics` even on pwr8 in this test.

Study notes: `is_lock_free` is the only place where unsupported targets are expected to fall back to a runtime call instead of a constant result.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/save-reg-params.c`
Purpose: Checks emission of the `"save-reg-params"` function attribute on AIX when `-msave-reg-params` is enabled.

Important symbols/configuration: Single function `foo`; `SAVE` vs `NOSAVE` prefixes.

Dependencies: Front-end function-attribute emission.

Integration role: Protects an AIX-specific codegen knob that influences prologue behavior.

Risks: Small test, but attribute omissions are silent ABI/codegen regressions.

Study notes: The body is intentionally trivial because only function attributes matter.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-attribute.c`
Purpose: Tests which globals receive the AIX `"toc-data"` IR attribute under `-mtocdata`.

Important symbols/configuration: Globals `g`–`p` cover scalar sizes, string pointers, alignment, custom sections, TLS, incomplete externs. `func_a`, `func_b`, `getAddress` keep symbols referenced.

Dependencies: AIX/XCOFF target, `-mtocdata`.

Integration role: Verifies front-end filtering and attribute attachment for TOC-placement candidates.

Risks: Eligibility depends on pointer size, alignment, section/TLS/incomplete-type rules, and differs between 32-bit and 64-bit for pointer-sized objects like `i`.

Study notes: In 64-bit mode, some globals get `#0` while oversized/aligned/section/TLS cases intentionally do not.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-attribute.cpp`
Purpose: C++ variant of TOC-data testing, including mangled names, namespace globals, static locals, and selective symbol lists.

Important symbols/configuration: `n`, static `s`, inline `test()` with static `counter`, namespace `MyNamespace::myVariable`, functions `a`, `b`, `c`. Runs compare blanket `-mtocdata` vs explicit list.

Dependencies: C++ mangling and linkage semantics under AIX/XCOFF.

Integration role: Ensures `-mtocdata` can target named C++ entities and that selection is symbol-based.

Risks: Linkage kind matters; the file explicitly distinguishes namespace globals, statics, and local statics. Selective-list behavior is easy to get wrong if matching uses source names instead of IR names.

Study notes: `counter` is `linkonce_odr` because it comes from an inline function; the test confirms TOC tagging respects that linkage.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-diagnostics.c`
Purpose: Negative/diagnostic coverage for `-mtocdata` in unsupported cases.

Important symbols/configuration: Cases include oversized objects (`a`, `b`, `d`), over-aligned (`c`), sectioned (`e`), TLS (`f`), incomplete externs (`g`, `h`), flexible array member (`t3`), aliased globals (`globalOneWithAlias`, `globalTwoWithAlias`), and local static `ll`.

Dependencies: Driver/frontend diagnostic emission under AIX/XCOFF.

Integration role: Ensures Clang warns and suppresses TOC tagging rather than misapplying it.

Risks: Diagnostics are user-facing API; text stability matters. Aliases and incomplete types are especially subtle eligibility exclusions.

Study notes: Final IR check confirms absence of any `"toc-data"` attribute anywhere, not just on the warned globals.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/toc-data-structs-arrays.cpp`
Purpose: Tests TOC-data eligibility boundaries for small structs and arrays on 32-bit vs 64-bit AIX.

Important symbols/configuration: Struct sizes 4/5/8/9 and array sizes 4/6/8/10 bytes via `short` arrays. `func_a` references them.

Dependencies: AIX/XCOFF `-mtocdata`, object-size/pointer-size rules.

Integration role: Captures that eligibility threshold depends on pointer width: more objects qualify on 64-bit than 32-bit.

Risks: Size accounting for padded structs and arrays must match ABI layout, not nominal field counts.

Study notes: `a5`, `a8`, `c`, `d` illustrate the cutoff differences clearly between `CHECK32` and `CHECK64`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-bool-pixel-altivec-init-no-parentheses.c`
Purpose: Tests Altivec source-compat mode behavior for vector-bool/pixel scalar casts without parenthesized scalar expressions.

Important symbols/configuration: Globals for `vector bool {char,short,int,long long}` and `vector pixel`; function `test_vector_bool_pixel_init_no_parentheses`. Modes: `mixed`, `gcc`, `xl`.

Dependencies: Altivec/VSX enabled, front-end parsing/semantics for `-faltivec-src-compat=*`.

Integration role: Locks down compatibility-mode differences: `mixed`/`gcc` reject these conversions; `xl` accepts and splats/builds vectors.

Risks: This is mostly semantic-mode coverage, so parser/semantic changes can break it even if IR backend is unchanged.

Study notes: The “no parentheses” distinction matters: the scalar is written as a plain cast target, not `(vector T)(expr)`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-bool-pixel-altivec-init.c`
Purpose: Similar to the previous file, but with parenthesized scalar expressions in casts.

Important symbols/configuration: Same vector-bool/pixel globals and same compatibility modes; function `test_vector_bool_pixel_init`.

Dependencies: Altivec/VSX plus source-compat mode handling.

Integration role: Shows that `mixed` accepts these as lane-0 initialization with remaining zeros, `xl` splats, and `gcc` rejects them.

Risks: Semantics differ by mode and by constant vs variable operand. IR shape reflects those mode-specific semantics.

Study notes: This file is useful to compare with the no-parentheses version: the syntax alone changes acceptance and initialization strategy.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-pixel-bool-ternary.c`
Purpose: Tests ternary-condition semantics when the condition is a vector bool or vector pixel comparison under different Altivec compatibility modes.

Important symbols/configuration: Functions `bi8`, `bi16`, `bi32`, `bi64`, `VecPixel`; `xl` mode lowers vector compare to predicate intrinsic plus scalar `select`, while `mixed`/`gcc` reject usage as a scalar condition.

Dependencies: Altivec predicate intrinsics like `llvm.ppc.altivec.vcmpequ*.p`.

Integration role: Captures nonstandard XL-compatible “vector comparison can feed ternary as scalar truth value” behavior.

Risks: Subtle front-end semantic rule. Comparison result is not a vector here; it is collapsed to a scalar predicate via PPC-specific intrinsics.

Study notes: The emitted unused `zext` is incidental; the key behavior is reduction from vector equality to scalar truth.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-pixel-bool.c`
Purpose: Tests equality comparison results for vector bool and vector pixel operands in GCC/mixed compatibility modes.

Important symbols/configuration: Functions return vector types from `a == b`; checks expect elementwise compare plus sign-extension of `<N x i1>` to the destination vector element type. `xl` mode is expected to error.

Dependencies: Generic vector compare lowering.

Integration role: Confirms that in these modes, `==` on vector bool/pixel yields a vector mask value, not a scalar condition.

Risks: Mode split is the main risk. Error behavior for XL is as important as successful lowering for GCC/mixed.

Study notes: This file complements the ternary tests: same operator, but here the result remains vector-shaped.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat-ternary.c`
Purpose: Ternary-condition coverage for ordinary Altivec vectors (`vector unsigned char`, `vector float`, etc.).

Important symbols/configuration: Functions `ui8`, `si8`, `ui16`, `si16`, `ui32`, `si32`, `si64`, `f32`, `f64`; `mixed` and `xl` accept scalarization through PPC predicate intrinsics, `gcc` rejects.

Dependencies: Altivec compare-predicate intrinsics and VSX double compare predicate for `vector double`.

Integration role: Documents source-compat semantics when vector comparisons are used where a scalar boolean is required.

Risks: Floating-point vector comparisons use dedicated predicate intrinsics, not generic `fcmp` reduction, so backend naming/selection changes matter.

Study notes: This is the non-bool/non-pixel analogue of `vector-compat-pixel-bool-ternary.c`.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/vector-compat.c`
Purpose: Equality-result coverage for ordinary Altivec vectors in GCC compatibility mode.

Important symbols/configuration: Same shape family as `vector-compat-ternary.c`, but functions return the vector result of `a == b`; `mixed` and `xl` error here, `gcc` succeeds.

Dependencies: Generic vector integer/FP compare lowering to `<N x i1>` then sign-extension.

Integration role: Confirms mode-specific interpretation of vector comparisons as vector-valued expressions.

Risks: Mode behavior is inverted relative to the ternary tests, so this file prevents accidental unification of incompatible semantics.

Study notes: `vector float` and `vector double` compare via `fcmp oeq`, then sign-extend into integer vector masks.

## `sources/llvm-project/clang/test/CodeGen/PowerPC/xcoff-comdat.cpp`
Purpose: Ensures AIX/XCOFF codegen does not emit LLVM `comdat` for this C++ vtable-related pattern.

Important symbols/configuration: Class `a` with inline virtual `d()` and out-of-line `e()`; single `CHECK-NOT: = comdat`.

Dependencies: C++ virtual function emission under XCOFF.

Integration role: Guards object-format-specific linkage policy differences versus ELF/COFF.

Risks: Small but important: introducing comdat on XCOFF would be a format/ABI mismatch.

Study notes: The test is intentionally minimal because only absence of comdat matters.

## `sources/llvm-project/clang/test/CodeGen/RISCV/Float16-arith.c`
Purpose: Tests RISC-V `_Float16` arithmetic lowering with and without native half support.

Important symbols/configuration: Globals `x`, `y`, `z`; function `f16_add`. Runs cover RV32/RV64 with no half support, `+zfh`, and `+zhinx`.

Dependencies: Target feature handling for half-precision ops.

Integration role: Ensures Clang promotes half ops to float when necessary, and keeps native `half` arithmetic when target features support it.

Risks: Distinguishing “native half arithmetic support” from mere type support is crucial; `zhinx` is treated like native here.

Study notes: This is a clean before/after example of legalization happening in the front end’s emitted IR, not only later in backend lowering.

## `sources/llvm-project/clang/test/CodeGen/RISCV/__fp16-convert.c`
Purpose: Checks scalar conversion semantics for `__fp16` on RISC-V.

Important symbols/configuration: Globals `y` and `z`; `bar1` converts `__fp16 -> short`, `bar2` converts `short -> __fp16`.

Dependencies: `__fp16` semantics in Clang; on RISC-V it is represented as `half` in IR but converted through `float` for arithmetic conversions.

Integration role: Guards the front-end rule that `__fp16` participates via float promotion in scalar conversions.

Risks: Easy to conflate with `_Float16`; this file specifically verifies the `fpext`/`fptrunc` through `float`.

Study notes: Use this alongside `Float16-arith.c` to distinguish storage type from arithmetic promotion rules.

## `sources/llvm-project/clang/test/CodeGen/RISCV/abi-empty-structs.c`
Purpose: Extensive ABI test for how RISC-V hard-float flattening treats empty structs/unions in C vs C++.

Important symbols/configuration: `empty`, `s1`–`s12`; runs cover RV32/RV64, C/C++, hard-float ABIs with `f`/`d`. Key distinctions: empty fields ignored for flattening, arrays of empty structs not ignored in C++, zero-length arrays handled differently, empty structs as parameters/returns disappear in C but not C++.

Dependencies: `<stdint.h>`, C/C++ language mode differences, RISC-V psABI rules.

Integration role: Protects subtle ABI classification logic that depends on both target ABI and source language.

Risks: Very high semantic subtlety. The comments explicitly note that some array-of-empty behavior is based on observed g++ behavior, not only explicit psABI text.

Study notes: `s5`/`s6` are the key C-vs-C++ divergence cases; `s9`/`s10`/`s11` show that truly empty structs vanish in C calling convention but still occupy a nominal byte in C++ ABI modeling.

## `sources/llvm-project/clang/test/CodeGen/RISCV/andes-intrinsics/non-policy/non-overloaded/nds_vd4dots.c`
Purpose: Verifies non-overloaded Andes vector dot-product intrinsic wrappers lower to the correct LLVM intrinsics for RV64.

Important symbols/configuration: Functions `test_nds_vd4dots_vv_*` and masked `_m` variants over `vint32*`/`vint64*`; all calls pass an immediate `i64 3` mode operand to `llvm.riscv.nds.vd4dots*`.

Dependencies: `<andes_vector.h>`, RISC-V vector types, target features `+zve64x` and `+xandesvdot`, LLVM intrinsic family `llvm.riscv.nds.vd4dots`.

Integration role: Confirms the Clang builtin header maps each LMUL/SEW specialization and mask type to the exact backend intrinsic signature.

Risks: Signature explosion makes this prone to copy/paste mismatches across vector widths and mask widths. The fixed trailing `3` operand is an ABI/API detail worth preserving.

Study notes: Masked forms add a `<vscale x N x i1>` mask but otherwise preserve the same intrinsic naming pattern; this file is a good catalog of the overload matrix.
