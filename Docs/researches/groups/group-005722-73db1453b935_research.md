## `sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-table-externref.c`
- Purpose/config: WebAssembly CodeGen test for `__externref_t` table builtins under `wasm32` with `+reference-types`; `RUN` pipes LLVM IR through `opt -passes=mem2reg` and checks exact intrinsic lowering. Important symbols are zero-length globals `table`, `const_table`, `other_table` and wrappers around `__builtin_wasm_table_get/set/size/grow/fill/copy`.
- Integration/risks/study notes: Verifies mapping to `llvm.wasm.table.*` externref intrinsics and the expected address spaces (`addrspace(1)` for tables, `addrspace(10)` for externref values), including `const`-qualified parameters. Coverage is intentionally structural, not behavioral; note the slightly non-obvious `table.copy` operand order in IR and that `const_table` still lowers to a mutable table-set intrinsic call.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-table-funcref.c`
- Purpose/config: Companion CodeGen test for function-reference tables, built with `wasm32` and `+reference-types`; defines `funcref_t` via `typedef void (*__funcref funcref_t)()` and checks lowering of table builtins on `table` and `other_table`.
- Integration/risks/study notes: Confirms Clang selects `llvm.wasm.table.get/set/grow/fill.funcref` and shared `llvm.wasm.table.size/copy`, using `addrspace(20)` for `funcref`. Scope is narrower than the externref variant: no `const` cases, so qualifier-handling coverage lives mainly in the sibling file.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/builtins-test-fp-sig.c`
- Purpose/config: Tests `__builtin_wasm_test_function_pointer_signature` under GC-enabled WebAssembly (`+gc`), across `wasm32`, `wasm64`, and experimental multivalue ABI; also verifies the diagnostic when GC is absent. Important symbols are the function-pointer typedefs spanning plain functions, varargs, pointers, `__externref_t`, `__funcref`, and single-value struct/union ABI cases.
- Integration/risks/study notes: The key integration point is lowering to variadic `@llvm.wasm.ref.test.func` with poison/type tokens that encode the canonicalized function signature. Good study target for frontend ABI lowering because struct and union cases rely on normal calling-convention lowering rather than builtin-specific logic; risk is brittleness if ABI lowering conventions or token encoding change.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/musttail.c`
- Purpose/config: Verifies target-dependent handling of `[[clang::musttail]]` for WebAssembly by compiling once with `+tail-call` and once without, using `-verify` prefixes `tail` and `notail`. It also probes `__has_attribute(musttail)` via `#warning`.
- Integration/risks/study notes: Main symbols are trivial `foo`/`bar`; the actual check is diagnostic behavior, not IR. Study note: this file is about attribute availability/reporting on the target, and the expected `unknown attribute 'clang::musttail' ignored` path shows the frontend gate is target-sensitive.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-arguments.c`
- Purpose/config: ABI-shape test for WebAssembly arguments/returns across `wasm32`, `wasm64`, and `-target-abi experimental-mv`. It covers primitive widths, struct/union passing, single-element aggregate coercion, sign/zero extension of small integers, enums, big enums, and bitfields.
- Integration/risks/study notes: Important symbols are `s1`, `s2`, `simple_union`, `bitfield1`, and the small wrapper functions whose signatures are checked. This is a dense ABI reference: standard ABI uses `byval`/`sret` for many aggregates, while experimental multivalue returns/passes them by value; risk is that many checks are signature-only and will churn if ABI rules or LLVM IR attributes change.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-call-main.c`
- Purpose/config: Verifies that an `argc/argv`-form `main` declaration is mangled even when only declared, not defined, in the translation unit. `foo()` calls `main(0, NULL)` and the check expects a call to `@__main_argc_argv`.
- Integration/risks/study notes: The only dependency is `<stddef.h>` for `NULL`. This is a focused name-lowering integration test between semantic `main` handling and IR emission; coverage is narrow and does not test the no-arg form.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-export-name.c`
- Purpose/config: Tests WebAssembly `export_name` attribute lowering under `wasm32-unknown-unknown-wasm`. `foo` is declared with `__attribute__((export_name("bar")))` and defined normally.
- Integration/risks/study notes: Checks two integration effects: `foo` is retained in `@llvm.used`, and the function attributes include `"wasm-export-name"="bar"`. Good study note for attribute-to-IR metadata mapping; scope is declaration/definition lowering only, not linker/export behavior.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-externref.c`
- Purpose/config: Simple CodeGen test for passing `__externref_t` values under `wasm32-unknown-unknown` with `+reference-types`. `externref_t` is typedef’d and passed through `handle` into `helper`.
- Integration/risks/study notes: Verifies that the value is stored/loaded as `ptr addrspace(10)` before the call, so the address-space model for extern references is preserved through ordinary parameter handling. Minimal scope: it tests frontend lowering of an argument path, not builtin or call-indirect behavior.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-funcref.c`
- Purpose/config: Broader `funcref` CodeGen test under `wasm32` with `+reference-types`, covering null builtin generation, plain identity/pass-through, casting a plain function pointer to `funcref`, direct calls through `funcref`, and calling a builtin-returning function pointer.
- Integration/risks/study notes: Important symbols are `funcref_t`, `fn_funcref_t`, `fn_t`, `__builtin_wasm_ref_null_func`, and the checked `addrspacecast` to `addrspace(20)`. Good study file for the distinction between ordinary code pointers and wasm funcref values; risk is brittleness around exact alloca/load form because checks are O0-like.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-import-module.c`
- Purpose/config: Tests lowering of `__attribute__((import_module("bar")))` on a WebAssembly declaration. `call()` invokes `foo()`, and the IR declaration should carry `"wasm-import-module"="bar"`.
- Integration/risks/study notes: This is an attribute emission test only; it does not combine with `import_name` or definition-side behavior. Useful as the module-side half of wasm import annotation coverage.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-import-name.c`
- Purpose/config: Parallel test for `__attribute__((import_name("bar")))` on a WebAssembly declaration. The important check is the function declaration attribute `"wasm-import-name"="bar"`.
- Integration/risks/study notes: Narrow frontend-to-IR metadata test; together with the import-module file it documents the split between wasm module name and field name annotations. No behavioral or linker coverage.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-main.c`
- Purpose/config: Confirms that the no-argument `main(void)` form stays unmangled for WebAssembly. The single check is `define i32 @main()`.
- Integration/risks/study notes: Serves as the counterpart to the argc/argv tests and isolates the frontend special-case for `main`. Very small surface area, so any naming rule changes here will be immediately obvious.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-main_argc_argv.c`
- Purpose/config: Confirms that `main(int argc, char **argv)` is renamed to `@__main_argc_argv` in emitted LLVM IR for `wasm32`.
- Integration/risks/study notes: This is the positive case matching `wasm-call-main.c`; together they cover definition-side and call-side name mangling for `main`. Only signature/name lowering is exercised.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-regparm.c`
- Purpose/config: Syntax/diagnostic test showing `__attribute__((regparm(2)))` is invalid on both `wasm32` and `wasm64`. The function body is irrelevant; only the expected error matters.
- Integration/risks/study notes: This is platform-constraint validation in the frontend rather than CodeGen. Useful as a guard against accidentally accepting x86-specific calling-convention attributes on WebAssembly.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-rotate.c`
- Purpose/config: Verifies builtin rotate lowering for `__builtin_rotateleft32` and `__builtin_rotateleft64` on wasm32/wasm64. The checks expect `llvm.fshl.i32`/`llvm.fshl.i64` after masking and, on wasm32, widening/truncation around `unsigned long`.
- Integration/risks/study notes: Important detail is ABI-dependent `unsigned long`: `test64` returns `i32` on wasm32 and `i64` on wasm64. This is a canonical example of builtin-to-generic-LLVM intrinsic lowering rather than wasm-specific intrinsics.

## `sources/llvm-project/clang/test/CodeGen/WebAssembly/wasm-varargs.c`
- Purpose/config: Tests WebAssembly varargs lowering with `va_start`, `va_arg`, and `va_end` for `int`, `long long`, a non-empty struct, and an empty struct followed by another aggregate. Includes `<stdarg.h>` and checks exact pointer arithmetic/alignment.
- Integration/risks/study notes: Important symbols are `struct S`, `struct Z`, and the generated `llvm.va_*`, `llvm.ptrmask`, and `llvm.memcpy` calls. Strong study value for wasm vararg layout rules, especially 8-byte alignment and zero-sized aggregate handling; risk is high sensitivity to ABI/layout implementation details.

## `sources/llvm-project/clang/test/CodeGen/X86/32bit-behavior-no-eval.c`
- Purpose/config: X86 floating-point evaluation test for 32-bit Windows without explicit `-ffp-eval-method`, run with SSE enabled, SSE disabled, and SSE-disabled plus `-ffast-math`. `addit` is checked for plain `fadd float` and for fast-math flags under the fast-math run.
- Integration/risks/study notes: The file isolates default evaluation behavior from the explicit-eval-method test next to it. Study note: despite SSE toggles, this case expects float-domain evaluation unless fast-math metadata changes the IR flags.

## `sources/llvm-project/clang/test/CodeGen/X86/32bit-behavior.c`
- Purpose/config: Companion strict-FP test using `-fexperimental-strict-floating-point` and explicit `-ffp-eval-method=source|double|extended` on i386 Windows with and without SSE. `addit` is checked for direct float ops in `source` mode and `fpext`/double `fadd`/`fptrunc` in `double`/`extended`.
- Integration/risks/study notes: This file documents frontend evaluation-method control rather than target math instruction selection. Important risk is check fragility if strict-FP IR patterns or the treatment of `extended` on this target changes.

## `sources/llvm-project/clang/test/CodeGen/X86/Float16-arithmetic.c`
- Purpose/config: Large `_Float16` arithmetic CodeGen test on `x86_64-unknown-unknown`, verifying that ordinary arithmetic promotes half to float, performs the operation, then truncates back to half. It covers binary ops, chained expressions, compound assignment, real/imag extraction, unary plus/minus, and mixed scalar/complex cases.
- Integration/risks/study notes: Important symbols are the many `_Float16` and `_Float16 _Complex` helpers; the core pattern is half-to-float promotion on targets without native half arithmetic. This is a useful study map for Clang’s usual arithmetic conversions with half types; risk is mostly IR-churn because checks pin exact temporary structure.

## `sources/llvm-project/clang/test/CodeGen/X86/Float16-complex.c`
- Purpose/config: Extensive `_Float16 _Complex` lowering test split across two target modes: with `+avx512fp16` (`AVX`) and without (`X86`). The file exercises real/complex add/sub/mul/div, mixed-operand forms, compound assignment, unary ops, and real/imag extraction.
- Integration/risks/study notes: Key integration point is native half arithmetic under AVX512-FP16 versus float promotion fallback otherwise; complex multiply/divide also fall back to libcalls like `__mulhc3`, `__mulsc3`, `__divhc3`, `__divsc3` in corner cases or non-native paths. High-value study file for target-feature-dependent complex lowering, but it is extremely brittle because it checks control flow, NaN slow paths, and exact storage layout.

## `sources/llvm-project/clang/test/CodeGen/X86/adc-builtins.c`
- Purpose/config: Tests `_addcarry_u32/_u64` and `_subborrow_u32/_u64` intrinsics from `<x86intrin.h>` in both C and C++. It expects lowering to `llvm.x86.addcarry.{32,64}` and `llvm.x86.subborrow.{32,64}` and checks extraction of carry/result components.
- Integration/risks/study notes: The C++ half also validates constexpr folding via `Result<T>` and many `static_assert`s, so this file covers both IR emission and constant evaluation semantics. Good reference for multi-result x86 intrinsic wrappers returning carry while storing arithmetic output through a pointer.

## `sources/llvm-project/clang/test/CodeGen/X86/adx-builtins.c`
- Purpose/config: Similar to `adc-builtins.c`, but for ADX `_addcarryx_u32/_u64` under `+adx` using `<immintrin.h>`. Checks still target the same `llvm.x86.addcarry.{32,64}` intrinsics.
- Integration/risks/study notes: Important distinction is feature gating and API surface, not different LLVM intrinsics. The constexpr coverage is only for addcarryx, so subtraction semantics remain exclusively in the ADC test.

## `sources/llvm-project/clang/test/CodeGen/X86/amx.c`
- Purpose/config: Smoke test for AMX builtin lowering with `+amx-int8` and `+amx-bf16`, using `<immintrin.h>`. `test_amx` invokes tile config load/store/release/zero, load/store tile memory ops, and several dot-product operations.
- Integration/risks/study notes: Checks direct lowering to `llvm.x86.*` AMX intrinsics such as `ldtilecfg`, `tileloadd64`, `tdpbssd`, and `tdpbf16ps`. This is broad but shallow coverage: it proves frontend builtin wiring, not typed tile API behavior.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_amx512_errors.c`
- Purpose/config: Diagnostic test for AMX-AVX512 row-conversion builtins under `+amx-avx512 +avx10.2`. It verifies range checking on `_tile_cvtrowd2psi`.
- Integration/risks/study notes: The important behavior is immediate-argument validation (`tile index` in `[0,7]`, row selector in `[0,255]`). This complements API/builtin lowering tests by asserting frontend constant-range enforcement.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_api.c`
- Purpose/config: Typed AMX API integration test using `__tile1024i` objects, `__tile_loadd`, `__tile_dpbssd`, `__tile_dp*`, and `__tile_stored` under `+avx512f +amx-int8 +amx-bf16 +amx-fp16`. It exercises both control flow (`cond` chooses `buf` vs `buf2`) and value-passing APIs.
- Integration/risks/study notes: Key symbols are tile descriptors initialized as `{row, col}` and the internal cast boundary between `<256 x i32>` vectors and `x86_amx` values via `llvm.x86.cast.{vector,to,from}.tile`. Good study target for the higher-level AMX C API; risk is that internal helper naming or tile representation changes would churn many checks.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_avx512_api.c`
- Purpose/config: Tests typed API wrappers for AMX-AVX512 conversion/move-row operations under `+amx-avx512 +avx10.2`. Functions return vector types such as `__m512`, `__m512bh`, `__m512h`, and `__m512i` from `__tile_*` helpers.
- Integration/risks/study notes: Verifies that typed tile objects are cast to `x86_amx` and then lowered to row-conversion intrinsics like `llvm.x86.tcvtrowd2ps.internal` and `llvm.x86.tilemovrow.internal`. This is a clean reference for how AMX tiles interoperate with AVX512 vector results.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_complex_api.c`
- Purpose/config: Typed API test for AMX complex FP16 operations under `+amx-bf16 +amx-complex`. It covers `__tile_cmmimfp16ps` and `__tile_cmmrlfp16ps` on `__tile1024i` operands.
- Integration/risks/study notes: The integration pattern matches other typed AMX APIs: vector-to-tile cast, internal intrinsic call, tile-to-vector cast back. Coverage is focused only on API wiring, so operand validation lives in sibling error tests.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_errors.c`
- Purpose/config: Frontend diagnostic test for AMX tile builtins under `+amx-tile +amx-int8 +amx-bf16 +amx-fp16`. It checks both tile-index range errors and “tile arguments must refer to different tiles” constraints.
- Integration/risks/study notes: This file documents semantic validation rules for low-level `_tile_*` builtins before IR generation. Study note: distinctness constraints are operation-specific and especially important for dot-product instructions.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8.c`
- Purpose/config: Smoke test for AMX FP8 builtins under `+amx-fp8`, checking direct lowering of `_tile_dpbf8ps`, `_tile_dpbhf8ps`, `_tile_dphbf8ps`, and `_tile_dphf8ps`.
- Integration/risks/study notes: Useful as the low-level builtin counterpart to the typed FP8 API file. Coverage is intentionally narrow: it proves the four instruction names map to the expected LLVM intrinsics.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_api.c`
- Purpose/config: Typed AMX FP8 API test using `__tile1024i` operands and destination pointers. Each function checks the standard vector/tile cast sequence and the corresponding `*.internal` intrinsic.
- Integration/risks/study notes: Good reference for high-level FP8 tile APIs, mirroring the structure of the int8/bf16 AMX API tests. Risks are the same as other typed AMX tests: internal representation and helper naming are baked into checks.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_errors.c`
- Purpose/config: Diagnostic test for AMX FP8 tile builtins under `+amx-tile +amx-fp8`, validating distinct-tile requirements for all four FP8 dot-product operations.
- Integration/risks/study notes: Small but important guard that semantic validation extends to newly added FP8 instructions. It does not test range errors, only aliasing constraints.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_fp8_inline_asm.c`
- Purpose/config: Inline-assembly emission test for FP8 AMX mnemonics in `asm volatile` blocks under `+amx-fp8`. It checks the exact asm strings preserved in LLVM IR for `tdpbf8ps`, `tdpbhf8ps`, `tdphbf8ps`, and `tdphf8ps`.
- Integration/risks/study notes: Important integration point is not builtin lowering but parsing/preserving AMX FP8 instruction names and clobbers (`tmm0`, `tmm6`, `tmm7`, flags/memory). This is a formatting/parsing test, so it is sensitive to asm printer spelling.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_inline_asm.c`
- Purpose/config: Similar inline-assembly preservation test for AMX BF16 instruction `tdpbf16ps` under `+amx-int8 +amx-bf16`.
- Integration/risks/study notes: Confirms the frontend accepts the AMX tile register names and preserves the exact asm template/clobber set into IR. Narrow scope, complementary to builtin/API tests.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_movrs.c`
- Purpose/config: Tests the low-level AMX MOVRS internal loaders under `+amx-movrs +avx512f`: `_tile_loaddrs_internal` and `_tile_loaddrst1_internal`. Checks expect `llvm.x86.tileloaddrs64.internal` and `llvm.x86.tileloaddrst164.internal`.
- Integration/risks/study notes: Important symbols are `STRIDE`, `buf`, and the explicit `row`/`col` parameters; unlike typed APIs, these helpers expose tile shape directly. Good study note for the distinction between raw internal entry points and the public typed/macro wrappers in the sibling file.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_movrs_api.c`
- Purpose/config: Public AMX MOVRS API test under `+amx-movrs`, covering typed wrappers `__tile_loaddrs`, `__tile_stream_loaddrs`, and macro forms `_tile_loaddrs`, `_tile_stream_loaddrs`.
- Integration/risks/study notes: Verifies both typed APIs lowering to `*.internal` intrinsics and macro forms lowering straight to `llvm.x86.tileloaddrs64`/`tileloaddrst164` with immediate tile IDs. This file is useful for understanding the split between descriptor-based and immediate-index entry points.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_movrs_errors.c`
- Purpose/config: Diagnostic test for MOVRS macros under `+amx-movrs`, checking immediate tile-index range enforcement on `_tile_loaddrs` and `_tile_stream_loaddrs`.
- Integration/risks/study notes: The negative `-1` case surfaces as `255`, showing unsigned-immediate normalization before range checking. Coverage is limited to frontend constant validation.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32.c`
- Purpose/config: Smoke test for low-level TF32 AMX builtin `_tile_mmultf32ps` under `+amx-tile +amx-tf32`, expecting `llvm.x86.tmmultf32ps`.
- Integration/risks/study notes: This is the raw builtin version; typed API, diagnostics, and inline asm are split into sibling files. Useful as the simplest proof that the builtin name is wired.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_api.c`
- Purpose/config: Typed API test for `__tile_mmultf32ps` under `+amx-tf32 +amx-bf16 +avx512f`. It checks the standard cast-to-tile, call `llvm.x86.tmmultf32ps.internal`, cast-back pattern.
- Integration/risks/study notes: Mirrors the AMX API design used elsewhere, so it is a good comparison point for how newer instruction families plug into the same tile representation. Coverage is emission-only.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_errors.c`
- Purpose/config: Diagnostic test for `_tile_mmultf32ps` range checking and distinct-tile constraints under `+amx-tf32`.
- Integration/risks/study notes: Documents the same frontend validation style used across AMX families: tile IDs in `[0,7]` and forbidden aliasing among operands. No IR or API-level coverage here.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tf32_inline_asm.c`
- Purpose/config: Inline-asm preservation test for the `tmmultf32ps` mnemonic under `+amx-tf32`.
- Integration/risks/study notes: Confirms parsing and IR emission of TF32 AMX assembly with tile-register clobbers. This is formatter/parser coverage, not builtin lowering.

## `sources/llvm-project/clang/test/CodeGen/X86/amx_tile.c`
- Purpose/config: Base typed AMX tile-object API test under `+amx-tile`, covering `__tile_loadd`, `__tile_stream_loadd`, `__tile_stored`, and `__tile_zero` with `__tile1024i`.
- Integration/risks/study notes: Important because it shows the common tile-object representation path used by many richer AMX APIs: descriptor `{row, col}` plus vector/tile casts around internal intrinsics. Good starting study file before the more specialized AMX families.

## `sources/llvm-project/clang/test/CodeGen/X86/amxavx512-builtins.c`
- Purpose/config: Low-level builtin test for AMX-AVX512 row conversion/move builtins under `+amx-tile +amx-avx512 +avx10.2`. It covers both variable-index and immediate-index forms returning AVX512 vectors.
- Integration/risks/study notes: Important symbols are `_tile_cvtrowd2ps`, `_tile_cvtrowps2bf16{h,l}`, `_tile_cvtrowps2ph{h,l}`, `_tile_movrow`, and their immediate-suffixed forms. This file complements the typed API variant by testing immediate builtin surfaces directly.

## `sources/llvm-project/clang/test/CodeGen/X86/amxcomplex-builtins.c`
- Purpose/config: Low-level builtin smoke test for AMX complex instructions `_tile_cmmimfp16ps` and `_tile_cmmrlfp16ps` under `+amx-tile +amx-complex`.
- Integration/risks/study notes: Confirms direct lowering to `llvm.x86.tcmmimfp16ps` and `llvm.x86.tcmmrlfp16ps`. This is the builtin-only counterpart to the typed API and diagnostic files.

## `sources/llvm-project/clang/test/CodeGen/X86/amxcomplex-errors.c`
- Purpose/config: Diagnostic test for AMX complex builtins under `+amx-complex`, checking tile-index ranges and at least one distinct-tile violation per instruction family.
- Integration/risks/study notes: Like other AMX error tests, it codifies frontend semantic constraints independent of code generation. Useful to compare against TF32/FP8 error coverage for consistency.

## `sources/llvm-project/clang/test/CodeGen/X86/att-inline-asm-prefix.c`
- Purpose/config: Assembler/printer test requiring an x86 target, checking that inline-asm instruction prefixes like `{vex}`, `{vex2}`, `{vex3}`, `{evex}`, `{disp8}`, and `{disp32}` are preserved in emitted assembly.
- Integration/risks/study notes: This is not about LLVM IR intrinsics; it tests text preservation through Clang’s inline-asm path into assembly output. Good study note for target-specific asm dialect extensions that must survive frontend parsing unchanged.

## `sources/llvm-project/clang/test/CodeGen/X86/attribute-cmpsd-no-error.c`
- Purpose/config: Negative diagnostic test ensuring `_mm_cmp_ps(a, b, 14)` is accepted inside a function with `__attribute__((target("avx")))` on both x86_64 and i386. The file expects no diagnostics.
- Integration/risks/study notes: The value here is regression protection: some earlier path likely misdiagnosed target-guarded use of compare intrinsics. There are no IR checks, so it only covers semantic acceptance.

## `sources/llvm-project/clang/test/CodeGen/X86/avx-builtins-constrained-cmp.c`
- Purpose/config: Large constrained-FP CodeGen test for AVX/SSE compare intrinsics under `-ffp-exception-behavior=maytrap` plus `#pragma float_control(except, on)`. It checks many `_mm*_cmp_*` forms on `__m256d`, `__m256`, `__m128d`, and `__m128`, mapping compare immediates to constrained `fcmp`/`fcmps` predicates or, for always-true/false forms, to legacy x86 compare intrinsics.
- Integration/risks/study notes: The core integration point is that exception behavior comes from AST/pragma metadata, not just the global command-line default, and that signaling vs non-signaling compares select `fcmps` vs `fcmp`. High-value study file for how x86 compare builtins bridge frontend floating-point semantics into LLVM constrained intrinsics; risk is sheer size and sensitivity to predicate naming or intrinsic selection changes.
