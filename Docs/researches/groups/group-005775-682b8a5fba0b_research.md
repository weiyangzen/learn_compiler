## `sources/llvm-project/clang/test/CodeGen/scoped-fence-ops.c`
Purpose: regression test for `__scoped_atomic_thread_fence` lowering across AMDGCN, SPIR-V, and x86_64. Important symbols are `fe1a` (constant release/workgroup fence), `fe1b` (runtime order lowered to `switch` over acquire/release/acq_rel/seq_cst), `fe1c` (runtime scope mapped to target syncscopes), and `fe2a`/`fe2b` (invalid order/scope constants). Integration role is front-end builtin lowering plus target-specific syncscope naming; notable risk is that invalid order currently folds to no-op while invalid scope falls back to a plain release fence, and AMDGCN OpenCL mode differences show up in addrspace(5) allocas.

## `sources/llvm-project/clang/test/CodeGen/semantic-interposition.c`
Purpose: checks how `-fsemantic-interposition`, its default opposite, and `-fhalf-no-semantic-interposition` affect IR linkage and module metadata. `func` should be `dso_local` only in the non-preemptible mode, while metadata `!"SemanticInterposition"` appears only under full semantic interposition; `foo` keeps globals, `ifunc`, and external calls live. Risk area is preemption-sensitive optimization behavior: wrong `dso_local` or missing metadata changes aliasing and interprocedural optimization legality.

## `sources/llvm-project/clang/test/CodeGen/set-visibility-for-decls.c`
Purpose: validates `-fapply-global-visibility-to-externs` for external variable and function declarations. Explicit `visibility("hidden"|"protected"|"default")` attributes must win over the global default, while plain `extern int var;` and `int func(void);` inherit the command-line visibility. Integration role is declaration attribute synthesis in CodeGen; risk is accidental application of TU-wide visibility to already-annotated declarations.

## `sources/llvm-project/clang/test/CodeGen/setjmp.c`
Purpose: verifies that `setjmp`-family APIs and `getcontext` are declared with LLVM `returns_twice` and are called normally from both C and C++. `f` allocates `jmp_buf`/`ucontext_t` and calls `setjmp`, `sigsetjmp`, `_setjmp`, `__sigsetjmp`, `_setjmpex`, and `getcontext`. Risk is optimizer unsoundness if any of these declarations lose `returns_twice`.

## `sources/llvm-project/clang/test/CodeGen/shadowcallstack-attr.c`
Purpose: checks `-fsanitize=shadow-call-stack` attribute emission and opt-out paths. `foo` should carry the `shadowcallstack` function attribute unless excluded via `no_sanitize("shadow-call-stack")` (`ATTR`) or via an ignorelist entry `fun:foo`; runs cover x86_64 and riscv32/64. Integration role is sanitizer attribute plumbing; risk is ignorelist mismatches or attribute leakage onto excluded functions.

## `sources/llvm-project/clang/test/CodeGen/shared-string-literals.c`
Purpose: smoke test around emission and possible sharing of identical string literals across globals and a callsite. `globalString`, `globalStringArray`, `anotherGlobalString`, and `printf("123")` force multiple references to `"abc"` and `"123"`. Risk is constant-merging regressions or duplicate literal emission.

## `sources/llvm-project/clang/test/CodeGen/sizeof-vla.c`
Purpose: ensures `sizeof` on a VLA becomes a runtime size computation. `f` creates `unsigned begin_set[n];` and passes `sizeof(begin_set)` to `g`, so the emitted IR must multiply by element size instead of treating it as a constant. Risk is VLA extent miscalculation or premature folding.

## `sources/llvm-project/clang/test/CodeGen/smiths-complex-div.c`
Purpose: verifies `_Complex float` division lowering with `-complex-range=improved` uses Smith’s numerically stable algorithm. `div` branches on `fabs(b.real)` vs `fabs(b.imag)` and computes quotient parts through the stable ratio path, matching the expected IR block structure. Integration role is complex arithmetic lowering; main risk is numerical instability or branch misselection regressions.

## `sources/llvm-project/clang/test/CodeGen/spir-half-type.cpp`
Purpose: checks that `_Float16` on `spir`/`spir64` lowers directly to LLVM `half` arithmetic and comparisons, not via `llvm.convert.to/from.fp16` intrinsics. `fcmp_const`, `fcmp`, `fadd`, `fsub`, `fmul`, and `fdiv` cover literal and variable comparisons plus basic ops. Risk is SPIR-specific half lowering asserting or routing through the wrong conversion path.

## `sources/llvm-project/clang/test/CodeGen/split-lto-unit-input.cpp`
Purpose: verifies that a `-fsplit-lto-unit` bitcode file, when consumed again, retains the regular-LTO side entities needed for C++ RTTI/vtables. Polymorphic `A`/`B` and `use()` force `_ZTI*`, `_ZTS*`, and `_ZTV*` symbols to survive into the emitted object and IR. Risk is the bitcode input pipeline dropping linked LTO material.

## `sources/llvm-project/clang/test/CodeGen/split-lto-unit.c`
Purpose: checks the `EnableSplitLTOUnit` module flag under thin LTO, full LTO, split-unit mode, and unified/distinct pipeline combinations. `main` exists only to create a module. Integration role is CodeGen option-to-module-flag propagation; risk is mismatched driver/frontend interpretation of split-LTO settings.

## `sources/llvm-project/clang/test/CodeGen/split-stacks.c`
Purpose: validates `-fsplit-stack` function attribute emission. `foo` and `main` should share an attribute set containing `"split-stack"`, while `nosplit` is exempt via `__attribute__((no_split_stack))`; without the flag, no function gets the attribute. Risk is loss of per-function override or accidental blanket annotation.

## `sources/llvm-project/clang/test/CodeGen/sret.c`
Purpose: checks ABI lowering for large struct returns via hidden sret pointers. `foo1`/`foo2` declarations, `foo3` definition, and `bar` callsites must use `sret(%struct.abc)`; AMDGCN additionally expects the sret pointer in alloca addrspace(5). Risk is target-specific sret address-space or attribute mismatches.

## `sources/llvm-project/clang/test/CodeGen/stack-arg-probe.c`
Purpose: tests the frontend marker for disabling stack argument probes on Windows targets. With `-mno-stack-arg-probe`, even empty `test1` should carry `"no-stack-arg-probe"`; without it, that attribute must be absent. Integration role is function attribute emission; risk is silent loss of a target ABI control knob.

## `sources/llvm-project/clang/test/CodeGen/stack-clash-protection.c`
Purpose: verifies that stack-clash protection emits function attrs and module flags for large fixed frames, VLAs, and `__builtin_alloca`. `large_stack`, `vla`, and `builtin_alloca` should all share `"probe-stack"="inline-asm"` and `"stack-probe-size"="8192"`. Risk is incomplete coverage for dynamic stack growth cases.

## `sources/llvm-project/clang/test/CodeGen/stack-protector-guard.c`
Purpose: checks stack protector guard configuration becomes LLVM module flags across multiple targets. `bar` uses a VLA to exercise the relevant code path, while RUN lines vary `-mstack-protector-guard`, `-reg`, `-offset`, and `-value-width`; AArch64 sysreg names and TLS register names for RISC-V/PPC are explicitly covered. Risk is target-specific option parsing drifting from emitted metadata names/values.

## `sources/llvm-project/clang/test/CodeGen/stack-protector-vars.cpp`
Purpose: tests per-variable `stack_protector_ignore` handling and the warning that `-fstack-protector-all` overrides it. `test1`–`test5` use large arrays and nontrivial `S` objects so CodeGen emits `!stack-protector !{i32 0}` metadata on selected allocas. Risk is inconsistent metadata placement across multiple allocas or missing override diagnostics.

## `sources/llvm-project/clang/test/CodeGen/stack-protector.c`
Purpose: covers function-level SSP attribute selection (`ssp`, `sspstrong`, `sspreq`) and interaction with SafeStack. `test1` has a VLA and should pick up the TU-selected protector level; `test2` uses `no_stack_protector` and should only keep `safestack` when that sanitizer is enabled. Risk is incorrect attr composition or failure to honor per-function opt-out.

## `sources/llvm-project/clang/test/CodeGen/stack-size-section.c`
Purpose: assembly-level regression for `-fstack-size-section`. `foo` is trivial, but the emitted assembly should contain `.stack_sizes` only when the flag is present. Risk is section emission being lost in backend plumbing.

## `sources/llvm-project/clang/test/CodeGen/stack-usage.c`
Purpose: checks `.su` stack-usage file generation, including source location reporting through an included file. `foo` has static stack use from `char a[8]`; included `bar` uses VLA-backed dynamic stack use. Risk is incorrect static/dynamic classification or bad file/line attribution.

## `sources/llvm-project/clang/test/CodeGen/stackrealign-main.c`
Purpose: verifies that custom stack alignment affects `main` differently from ordinary functions. With `-mstack-alignment=64`, `main` gets `"stackrealign"` and module flag `override-stack-alignment = 64`, while `other` does not; default mode must not emit that metadata. Risk is entry-point-specific realignment logic bleeding onto non-entry functions.

## `sources/llvm-project/clang/test/CodeGen/stackrealign.c`
Purpose: minimal check that `-mstackrealign` adds the `"stackrealign"` function attribute. Empty `test1` is sufficient because only the attribute set matters. Risk is dropped target option propagation.

## `sources/llvm-project/clang/test/CodeGen/statements.c`
Purpose: codegen smoke test for statement-related corner cases accepted under downgraded diagnostics. It covers mismatched `return` statements, multiple labels, label-address constants in static initializers, computed `goto`, and indirect `goto *b` with a `void *` label table. Risk is IR generation around GNU labels-as-values and tolerated semantic errors.

## `sources/llvm-project/clang/test/CodeGen/static-forward-decl-fun.c`
Purpose: ensures a forward-declared `static` function can initialize globals both before and after its definition. `staticuse1` and `staticuse2` point at `staticfun`, which is defined in between. Risk is wrong linkage or inability to form an address constant before function body emission.

## `sources/llvm-project/clang/test/CodeGen/static-forward-decl.c`
Purpose: tests tentative static definition followed by an initialized definition. `j` takes the address of `i` before `i` is defined as `10`, and the final emitted global must reflect the initialized storage. Risk is duplicate global creation or losing the initializer.

## `sources/llvm-project/clang/test/CodeGen/static-local-union.c`
Purpose: smoke test for static local initialization of an anonymous union array. `a()` defines `static union{int a;} r[2] = {1,2};` and returns `r[1].a`. Risk is aggregate constant formation for anonymous union arrays.

## `sources/llvm-project/clang/test/CodeGen/static-order.c`
Purpose: checks that repeated static declarations/definitions preserve the final nonzero initializer and do not regress to a `zeroinitializer`. `a` is declared twice, then defined with `{10}`, and `f()` reads `a.a`. Risk is declaration ordering bugs during global emission.

## `sources/llvm-project/clang/test/CodeGen/staticinit.c`
Purpose: broad static-initializer regression suite. It covers local statics for scalars, arrays, string pointers, structs, a pointer-to-local-static array (`g`), null-based pointer arithmetic in a struct initializer (`foo`), function address cast to integer (`f1`), and a switch-scoped static buffer (`f2`). Risk areas are constant expression evaluation, local-static naming, and pointer constant lowering.

## `sources/llvm-project/clang/test/CodeGen/stdcall-fastcall.c`
Purpose: extensive i386 calling-convention ABI test for `fastcall`, `stdcall`, and `thiscall`. `f4`–`f6`, function-pointer globals `pf1`–`pf6`, K&R-style `f7`, many `bar*` wrappers, and `foo14` (fastcall sret return) collectively verify callconv names, `inreg`, `byval`, and sret placement. Risk is ABI drift in argument expansion/coercion or call-site convention tagging.

## `sources/llvm-project/clang/test/CodeGen/stmtexpr-init.c`
Purpose: tests GNU statement expressions that create internal static storage during initialization. `T1` returns the address of a statement-local `static char _x`, while macro `ARRAY_PTR(...)` builds internal `static const struct sized_array` objects used in `T2`. Risk is mishandling lifetime/linkage of statement-expression statics or flexible-array-style constant layout.

## `sources/llvm-project/clang/test/CodeGen/strict-bool.c`
Purpose: verifies bool load semantics under `-load-bool-from-mem={strict,truncate,nonzero}` and with UBSan. `foo` and `bar` cover `_Bool` and `unsigned _BitInt(1)` field loads, while `vec` checks vector-bool lowering to `<... x i1>`. Risk is attaching invalid `!range` metadata, folding to the wrong mask/compare behavior, or conflicting with sanitizer checks.

## `sources/llvm-project/clang/test/CodeGen/strictfp-elementwise-builtins.cpp`
Purpose: regression matrix for strict-FP vector builtins under strict rounding/exception mode. `strict_fadd` is the baseline showing constrained arithmetic; most `strict_elementwise_*` wrappers are checked for constrained intrinsics, while `abs`, `maximum`, and `minimum` intentionally demonstrate broken unconstrained lowering. Study note: this file is documenting known strictfp gaps, not just success cases.

## `sources/llvm-project/clang/test/CodeGen/strictfp_builtins.c`
Purpose: verifies builtin math/classification lowering honors AST-local strict exception behavior from `#pragma float_control(except, on)`, not just the global `-ffp-exception-behavior=maytrap`. Macro `P` formats builtin results through `p`, and functions cover `fpclassify`, `isinf`, `isfinite`, `isnan`, `isnormal`, and `isinf_sign` for several FP types. Risk is using unconstrained comparisons or wrong `llvm.is.fpclass` masks under strict mode.

## `sources/llvm-project/clang/test/CodeGen/string-literal-short-wstring.c`
Purpose: checks literal encoding when `wchar_t` is `unsigned short`, including ABI-specific linkage for wide string constants. It validates UTF-8 emission for narrow strings, UTF-16 emission for `L"..."`, and multichar literal truncation (`'ab'` to `'b'`). Risk is target ABI changing constant linkage/alignment or wrong UTF conversion.

## `sources/llvm-project/clang/test/CodeGen/string-literal-unicode-conversion.c`
Purpose: regression suite for source-encoding conversion and literal typing across C and C++11. `f` binds ISO-8859-1 narrow text, UTF-8 Cyrillic, wide literals, and `u8`/`u`/`U`/raw literal variants; checks differ when `wchar_t` is short. Risk is incorrect transcoding, especially when language mode or wchar width changes.

## `sources/llvm-project/clang/test/CodeGen/string-literal.c`
Purpose: comprehensive literal emission test for plain, wide, UTF-8/16/32, concatenated, and raw strings across C, C11, and C++11. `main` merely instantiates constants so FileCheck can validate sizes, encodings, and concatenation behavior. Risk is language-mode-specific literal typing or surrogate pair/UTF conversion regressions.

## `sources/llvm-project/clang/test/CodeGen/strlen-inline-builtin-redecl.c`
Purpose: ensures a clang-generated `strlen.inline` helper is not left behind once an external `strlen` definition appears. The `extern inline gnu_inline` `strlen` returns `1`, `mystrlen` uses it, then a real `strlen` definition returning `2` shadows it for `yourstrlen`. Risk is stale internal inline helpers surviving symbol shadowing.

## `sources/llvm-project/clang/test/CodeGen/struct-comma.c`
Purpose: smoke test for aggregate assignment through a comma expression. `a(struct S* b)` assigns `*b = (r(), x);`, so CodeGen must preserve the side-effecting call to `r()` and then copy aggregate `x`. Risk is losing side effects or misclassifying the aggregate rvalue.

## `sources/llvm-project/clang/test/CodeGen/struct-copy.c`
Purpose: checks both direct struct assignment and explicit `__builtin_memcpy` lower to `llvm.memcpy`. `foo` copies `*Q` into `*P`; `bar` calls `__builtin_memcpy(P, Q, sizeof(struct x))`. Risk is aggregate copy scalarization or missing pointer attribute propagation on the intrinsic declaration.

## `sources/llvm-project/clang/test/CodeGen/struct-init.c`
Purpose: mixed initializer regression test. It covers an offsetof-like pointer subtraction in `ini_entries`, a 1-bit bitfield initializer (`ABHFBF`), a Neon/vector scalar-splat constant in `foo`, and final type emission for a function-pointer-containing struct `fp_struct_foo`. Risk is unusual constant-expression typing and target-specific vector initializer lowering.

## `sources/llvm-project/clang/test/CodeGen/struct-matching-constraint.c`
Purpose: ARM NEON inline-asm constraint test for matching vector operands. Function `b` uses `"=w"` outputs with an input constraint `"0"(luma)` across `vmov.16` and `vtrn.16`, checking that the register class and matching constraint are accepted. Risk is inline-asm operand tying for vector types.

## `sources/llvm-project/clang/test/CodeGen/struct-passing.c`
Purpose: tests ABI lowering and memory-effect attributes for by-value structs returned, passed, and used in varargs. `f0`–`f9` declarations cover `const`/`pure` plus sret/byval cases; `ps[]` retains those types; `test` verifies callsite attrs for varargs with `T1` versus pointer arguments. Risk is divergence between function attrs and callsite memory effects or incorrect vararg byval lowering.

## `sources/llvm-project/clang/test/CodeGen/struct-union-BE.c`
Purpose: ensures `va_arg` of tiny structs/unions on big-endian targets reads the right byte, not a padded high-byte slot. `fstr` and `funi` fetch a one-byte struct/union from `va_list` and abort if the value is not `10`; FileCheck asserts missing GEP offsets that previously skipped bytes. Risk is endian-sensitive ABI bugs in vararg aggregate access.

## `sources/llvm-project/clang/test/CodeGen/struct-x86-darwin.c`
Purpose: validates Darwin i386 record layout and bitfield packing via `-fdump-record-layouts-simple`. Global instances force layout emission for ordinary structs and multiple bitfield patterns, and FileCheck matches both LLVM struct types and `CGBitFieldInfo` offsets/sizes. Integration role is ABI layout correctness rather than executable IR behavior.

## `sources/llvm-project/clang/test/CodeGen/struct.c`
Purpose: broad smoke suite for C struct semantics in CodeGen: anonymous structs, nested members, pointer indirection, self-referential types, returned structs, flexible arrays, compound literals, packed structs, `va_arg` of structs, and forward-declared struct return types. There are no exact IR checks; success is “emit LLVM without crashing/miscompiling obvious constructs.” Risk is aggregate lvalue/rvalue handling across many old C corner cases.

## `sources/llvm-project/clang/test/CodeGen/svboolx2_t.cpp`
Purpose: AArch64 SVE ABI test for `__clang_svboolx2_t`. `foo` round-trips the type, `foo2` returns the result of `bar()`, and `foo3` forwards through `bar2(arg)`; expected IR shows the type coerced as `{ <vscale x 16 x i1>, <vscale x 16 x i1> }`. Risk is scalable-predicate tuple pass/return lowering drift.

## `sources/llvm-project/clang/test/CodeGen/svboolx4_t.cpp`
Purpose: same ABI coverage as the x2 test, but for `__clang_svboolx4_t` as a four-element scalable predicate aggregate. `foo3` is the most informative path because it stores the incoming tuple, re-extracts four elements, and passes them to `bar2`. Risk is multi-register aggregate expansion becoming inconsistent between caller and callee.

## `sources/llvm-project/clang/test/CodeGen/swift-async-call-conv.c`
Purpose: checks Swift async calling convention lowering and `musttail` formation. `SWIFTASYNCCALL` functions like `async_branch`, `async_loop`, and `async_mutual_loop*` must tail-call other async functions when the return is direct; `async_not_all_tail` demonstrates only the last call can be `musttail`; `sync_calling_async` and `c_calling_async` show non-async callers do ordinary calls; the C++ `S` methods and `test_coerced` cover method dispatch and coerce-and-expand temporaries. Risk is ABI breakage if tail-call eligibility or `swiftasync` context passing changes.

## `sources/llvm-project/clang/test/CodeGen/swift-async-extended-fp.c`
Purpose: assembly-level regression for `-fswift-async-fp` modes (`auto`, `never`, `always`) on Darwin x86_64 and arm64. `async_context_1` is empty, but its prologue should either set the extended frame-pointer flag directly, reference `_swift_async_extendedFramePointerFlags`, or do neither depending on target OS version and mode. Risk is version-gated ABI logic regressing silently.

## `sources/llvm-project/clang/test/CodeGen/swift-call-conv.c`
Purpose: minimal check that Clang maps Swift attributes to LLVM call conventions on Windows targets. `f` should be `swiftcc`, and `f_async` should be `swifttailcc`. Risk is frontend attribute translation drift.

## `sources/llvm-project/clang/test/CodeGen/switch-dce.c`
Purpose: regression suite for frontend dead-switch elimination and simplification. `test1`–`test12` cover constant conditions, default-only paths, braces, skipped var decls, and unreachable cases; `test13` checks fallthrough code is not duplicated when a case body calls recursively then falls into another case. Risk is CFG corruption or duplicated side effects during AST-to-IR simplification.

## `sources/llvm-project/clang/test/CodeGen/switch.c`
Purpose: optimized switch lowering test focused on case ranges, empty ranges, default placement, and constant folding. `foo4t`, `f8`, `f9`, `f10`, `f11`, `f12`, and `f13` are especially about GNU range semantics and unsigned/signed empty-range handling; `f14` protects against deleting a block that later needs references. Risk is incorrect range normalization leading to wrong constants or loops.

## `sources/llvm-project/clang/test/CodeGen/sysv_abi.c`
Purpose: verifies per-function `sysv_abi` overrides on x86_64 across Windows-like and SysV triples. `take_stringref` must receive `struct StringRef` as split scalar args, while `take_m256`/`take_m512` should receive vectors directly only when AVX/AVX512 features permit it; otherwise they are passed byval. Risk is mixing SysV aggregate classification with the default Win64 rules.

## `sources/llvm-project/clang/test/CodeGen/target-addrspace.cpp`
Purpose: tests explicit and inferred address-space lowering on NVPTX and AMDGPU. `f`, `p1`, `p2`, `p3`, `t1`, and `t3` cover generic pointers, AS3 pointers, `addrspacecast`, template instantiation on address-space-qualified types, and AMDGPU’s nonzero alloca addrspace. Risk is wrong mangling or loss of target address-space distinctions across calls and returns.

## `sources/llvm-project/clang/test/CodeGen/target-avx-abi-diag.c`
Purpose: diagnostic test for ABI-changing AVX/AVX512 vector parameters when target features are missing. `call_warn` expects warnings when neither side is attributed, `call_errors` expects errors when only the callee is feature-attributed, and `call_avx256_ok`/`call_avx512_ok2` are the non-diagnostic control cases. Risk is ABI warnings/errors being under- or over-emitted.

## `sources/llvm-project/clang/test/CodeGen/target-builtin-error-2.c`
Purpose: proves runtime feature checks do not make feature-gated builtins legal in the current function. In `wombat`, the `if (__builtin_cpu_supports("avx"))` branch still may not call `__builtin_ia32_vpermilvarps` unless the function itself has AVX enabled. Risk is conflating runtime dispatch with compile-time subtarget requirements.

## `sources/llvm-project/clang/test/CodeGen/target-builtin-error-3.c`
Purpose: mixed negative test for builtin feature requirements and vector ABI warnings. `convert_half(float8)` errors because `__builtin_ia32_vcvtps2ph256` needs `f16c`; later, `avx_test2` warns because passing `float16` without `avx512f` changes the ABI, while `test2` being `always_inline` makes the callsite acceptable. Risk is subtle interaction between inline expansion, builtin gating, and ABI diagnostics.

## `sources/llvm-project/clang/test/CodeGen/target-builtin-error.c`
Purpose: simplest feature-gating failure: `foo` calls `__builtin_ia32_addsubps` and should diagnose that SSE3 is required. Integration role is baseline builtin feature enforcement. Risk is accidental relaxation of builtin checks.

## `sources/llvm-project/clang/test/CodeGen/target-builtin-noerror.c`
Purpose: positive coverage for target-attributed x86 builtins and builtin CPU feature/string recognition. `bar` and `qq_avx` use AVX-only intrinsics legally inside `target("avx")` functions, `qq` demonstrates runtime dispatch to an AVX version, `fma_1`–`fma_3` check allowed feature sets for one builtin, and the large `verifyfeaturestrings` / `verifycpustrings` lists lock accepted spellings. Risk is frontend rejecting valid names or misclassifying feature combinations.

## `sources/llvm-project/clang/test/CodeGen/target-data.c`
Purpose: giant golden-file test for module `target datalayout` strings across many triples, ABIs, CPUs, and SPIR-V variants. There is no functional code; the IR header itself is the output under test. Integration role is Clang target-info to LLVM datalayout mapping; risk is silent ABI layout drift when target descriptions change.

## `sources/llvm-project/clang/test/CodeGen/target-features-error-2.c`
Purpose: negative tests for missing x86 target features and feature-sensitive inlining. Each `NEED_*` block exercises a specific builtin requirement (`avx`, `avx512f`, `movdiri`) or an `always_inline` helper with a superset target string (`clwb`). Risk is incomplete feature dependency checking or incorrect inlining diagnostics.

## `sources/llvm-project/clang/test/CodeGen/target-features-error-3.c`
Purpose: checks `flatten` does not suppress target-feature safety checks. `foo` requires `sse4.1`; `bar` is `flatten` and should still error because flattening would force an unsupported call/inlining context. Risk is flatten bypassing feature compatibility rules.

## `sources/llvm-project/clang/test/CodeGen/target-features-error-4.c`
Purpose: variant of the previous test where the caller explicitly disables `sse4.1` via `target("no-sse4.1")`. `bar` calling `foo` must still diagnose under `flatten`. Risk is negative target attributes not being incorporated into compatibility checks.

## `sources/llvm-project/clang/test/CodeGen/target-features-error-5.c`
Purpose: same feature-mismatch diagnostic, but with TU-wide `+sse4.1` and a caller that locally disables it. `foo` is plain and therefore allowed globally; `bar` explicitly opts out and must error when flattening the call. Risk is local target masks not overriding translation-unit defaults.

## `sources/llvm-project/clang/test/CodeGen/target-features-error.c`
Purpose: base case for inlining across feature boundaries. `foo` is `always_inline,target("avx")`; `bar` is plain and must receive an error because inlining would require AVX in the caller. Risk is always_inline overriding subtarget legality.

## `sources/llvm-project/clang/test/CodeGen/target-features-no-error-2.c`
Purpose: positive control for feature-compatible flattening. Both `foo` and `bar` require `sse4.1`, so `bar` calling `foo` under `flatten` should be accepted. Risk is false-positive feature mismatch diagnostics.

## `sources/llvm-project/clang/test/CodeGen/target-features-no-error.c`
Purpose: verifies that negative baseline features do not overconstrain unrelated positive requirements. TU codegen disables `sse2`, but `foo` only requires `sse`, so `bar` calling `always_inline foo` is legal. Risk is feature comparison treating “not sse2” as incompatible with “needs sse”.

## `sources/llvm-project/clang/test/CodeGen/tbaa-array.cpp`
Purpose: tests TBAA generation for array members, flexible arrays, incomplete arrays, and `may_alias` array element types under old vs new struct-path modes. `foo`–`bar7` perform loads from array-backed subobjects and check the attached tags. Risk is losing member context for array elements or mishandling `may_alias` arrays.

## `sources/llvm-project/clang/test/CodeGen/tbaa-base.cpp`
Purpose: verifies TBAA for accesses through base subobjects, including virtual inheritance. `f1`/`f2` load `A::y` through `B` and `C`, while `f3`/`f4` do the same through virtual base `A` in `D`/`E`. Risk is incorrect base-offset path computation in alias metadata.

## `sources/llvm-project/clang/test/CodeGen/tbaa-cast.cpp`
Purpose: ensures lvalues built through casts still get the destination type’s TBAA. `foo` casts `p->bytes` to `V*` and stores to `n`, so the store should carry `V::n` metadata rather than char-array metadata. Risk is precision loss after reinterpret-style casts.

## `sources/llvm-project/clang/test/CodeGen/tbaa-class.cpp`
Purpose: large C++ TBAA test over nested classes, inheritance, multiple inheritance, virtual bases, and context-sensitive paths. Functions `g`–`g14` compare same-typed and related-typed field stores, and the old/new metadata blocks show how path-aware TBAA distinguishes subobject context. Risk is alias metadata becoming too coarse across complex class layouts.

## `sources/llvm-project/clang/test/CodeGen/tbaa-for-vptr.cpp`
Purpose: checks TBAA for vtable pointer loads/stores. `CreateA`, `CallFoo`, and `A`’s constructor should carry a special “vtable pointer” tag when optimization or ThreadSanitizer requires TBAA, but plain non-TSan/no-opt runs should omit it. Risk is either missing vptr metadata in important modes or over-emitting it in modes that intentionally suppress TBAA.

## `sources/llvm-project/clang/test/CodeGen/tbaa-matrix.c`
Purpose: validates TBAA for matrix extension types. `load_double_matrix`, `load_float_matrix`, and `load_int_matrix` show matrix element types map to the same scalar tags used by `load_double_matrix_and_scalar`, while `load_may_alias_matrix` proves `may_alias` element types disable extra precision. Risk is matrix lowering bypassing normal scalar alias rules.

## `sources/llvm-project/clang/test/CodeGen/tbaa-ms-abi.cpp`
Purpose: regression test that TBAA works under the Microsoft C++ ABI and does not choke on MS-mangled type names. `StructB::StructB` assigns inherited virtual-base member `a = 42`, and the store should carry `StructA`/`int` metadata. Risk is crashes or malformed tags when RTTI-style names are used.

## `sources/llvm-project/clang/test/CodeGen/tbaa-pointers.c`
Purpose: compares default pointer TBAA against `-no-pointer-tbaa` for multi-level pointers, const/volatile qualifiers, struct pointers, VLA parameters, typedef’d anonymous structs, and `void **`. Functions from `p2unsigned` through `void_ptrs` demonstrate the generated `p1/p2/p3/p4` alias nodes and fallback to generic `any pointer` when disabled. Risk is either over-precise pointer aliasing or losing qualifier/type layering unexpectedly.

## `sources/llvm-project/clang/test/CodeGen/tbaa-reference.cpp`
Purpose: checks that C++ references are modeled like pointer members in TBAA. `B::B` stores the incoming `S&` into member `s`, and `B::get` loads it back; runs compare old/new struct-path mode and pointer-TBAA on/off. Risk is treating reference members as raw untyped pointers and losing member context.

## `sources/llvm-project/clang/test/CodeGen/tbaa-struct-bitfield-endianness.cpp`
Purpose: verifies `!tbaa.struct` slices for a struct containing bitfields remain consistent across little- and big-endian AArch64. `copy` lowers to `llvm.memcpy` with explicit field ranges for bitfield storage, `f5`, and `f6`. Risk is endianness leaking into byte-range metadata and confusing later optimizations.

## `sources/llvm-project/clang/test/CodeGen/tbaa-struct-relaxed-aliasing-with-tsan.cpp`
Purpose: ensures ThreadSanitizer plus `-relaxed-aliasing` does not attach TBAA to copy-generated instructions. `copyStruct` and `copyInt` are simple assignment wrappers, and the check is explicitly `CHECK-NOT: !tbaa`. Risk is misleading alias metadata on instrumented copies.

## `sources/llvm-project/clang/test/CodeGen/tbaa-struct.cpp`
Purpose: comprehensive copy-metadata test for structs, unions, bitfields, zero-width bitfields, and `may_alias` typedefs. `copy`–`copy12` all become `llvm.memcpy`, with old mode expecting `!tbaa.struct` and new mode often expecting a whole-object `!tbaa` plus, for bitfields, retained `!tbaa.struct`. Risk is incorrect copy granularity or loss of special union/bitfield handling.

## `sources/llvm-project/clang/test/CodeGen/tbaa-thread-sanitizer.cpp`
Purpose: smoke test that relaxed aliasing with ThreadSanitizer does not crash and emits no TBAA in a constructor/temporary scenario. `equal_range` constructs `pair(iterator())`, forcing reference-like object setup. Risk is TSan/TBAA interaction during temporary materialization.

## `sources/llvm-project/clang/test/CodeGen/tbaa-vec.cpp`
Purpose: confirms vector-typed members are treated as may-alias and therefore use omnipotent-char TBAA. In `foo`, stores to `A::a`/`A::b` should not get a more precise vector-field tag. Risk is over-precise alias metadata for vector objects.

## `sources/llvm-project/clang/test/CodeGen/tbaa.c`
Purpose: C-side scalar TBAA test for enums with inferred and explicit underlying types. `g0`–`g3` show `EnumAuto32`, `EnumAuto64`, `Enum16`, and `Enum8` loads/stores sharing the tag of their storage type width. Risk is wrong enum-to-underlying-type mapping in metadata generation.

## `sources/llvm-project/clang/test/CodeGen/tbaa.cpp`
Purpose: C++/typedef-struct analogue of the struct/class TBAA tests, focused on nested records, same-layout but distinct names, zero-length bitfields, and path-sensitive field identity. `g`–`g15` compare stores to related subobjects under old and new struct-path schemes. Risk is alias metadata becoming too coarse in nested aggregates or too fine across nominally aliasable typedef-equivalent types.
