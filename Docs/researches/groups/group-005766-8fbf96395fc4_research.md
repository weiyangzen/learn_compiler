## `sources/llvm-project/clang/test/CodeGen/cxx-condition.cpp`
Purpose: regression test for C++ condition-scope declarations in `if`/`while`/`for`/`switch`. Important symbols are local condition variables like `x`; integration is pure CodeGen smoke coverage for scoping/lifetime lowering, with risk around reuse of `x` across branches/loop bodies and study focus on how `%clang_cc1 -emit-llvm` handles declaration-in-condition constructs.

## `sources/llvm-project/clang/test/CodeGen/cxx-default-arg.cpp`
Purpose: verifies default-argument emission is IR-equivalent whether omitted at call sites or made explicit via `DEFARG`. Important symbols: `f` with defaults from globals `x`, `s`, `c`, and macro gate `CLANG_GENERATE_KNOWN_GOOD`; integration role is ABI-sensitive call lowering coverage for scalars, structs, and complex numbers, with risk in argument elision order and default materialization.

## `sources/llvm-project/clang/test/CodeGen/cxx-value-init.cpp`
Purpose: checks value-initialization codegen for enums, builtin scalars, and complex types. Symbols `v1`-`v5` exercise zero-initialization paths; study note is that `E()`, `float()`, and `typeof(_Complex T)()` should lower to zero values without extra constructors or runtime helpers.

## `sources/llvm-project/clang/test/CodeGen/darwin-sdk-version.c`
Purpose: verifies `-target-sdk-version` becomes LLVM module flag metadata on Darwin. There is no executable logic; integration role is target configuration plumbing, and the main risk is stale/malformed SDK version metadata affecting downstream tools.

## `sources/llvm-project/clang/test/CodeGen/darwin-string-literals.c`
Purpose: validates Darwin string literal lowering, especially `__builtin___CFStringMakeConstantString` and UTF-16 `__ustring` placement. Globals `g0`-`g3` depend on Apple triple selection; study note is section placement and encoding fidelity for CFString-backed constants.

## `sources/llvm-project/clang/test/CodeGen/darwin-target-variant.c`
Purpose: checks Darwin target-variant triple and SDK version are emitted as module flags. Important configuration is `-darwin-target-variant-triple` plus separate base/variant SDK versions; integration role is linker/runtime environment annotation, with risk in mismatched variant metadata.

## `sources/llvm-project/clang/test/CodeGen/darwin-thread-specifier.c`
Purpose: confirms `__thread` becomes `thread_local` on supported Darwin targets. Symbol `b` is the only probe; this is ABI/storage-class coverage with risk around TLS support gating by target OS version.

## `sources/llvm-project/clang/test/CodeGen/decl-in-prototype.c`
Purpose: regression coverage for declarations embedded in prototypes, including anonymous enums/structs and debug-info-enabled codegen. Symbols `f1`, `f2`, `f`, and `pr31366` validate constant visibility and nested declarator handling; risk is frontend symbol leakage or crashes when prototype-scope types feed debug metadata.

## `sources/llvm-project/clang/test/CodeGen/decl.c`
Purpose: broad initializer/codegen regression suite for locals, globals, unions, packed structs, recursive function-pointer structs, and constant merging. Symbols `test1`-`test8`, `test5w/test5y`, `global_dc`, and `x0/x1/x2/x3` cover memcpy/memset emission, constant globals, packed layout, and indirect-call ABI; study note is that this file is a grab bag of CodeGen corner cases where layout or constant-folding regressions are easy.

## `sources/llvm-project/clang/test/CodeGen/default-address-space.c`
Purpose: tests default global address space handling on `amdgcn---amdgiz`, including globals, arrays, pointers, and stack allocas in private addrspace(5). Symbols `foo`, `ban`, `A`, `B`, `test1`-`test4` depend on addrspace casts and default AS rules; risk is incorrect pointer/address-space conversions causing invalid IR or wrong backend access semantics.

## `sources/llvm-project/clang/test/CodeGen/default-function-attr.c`
Purpose: checks `-default-function-attr foo=bar` attaches string attributes to emitted functions. Only `foo()` matters; integration role is command-line-to-IR attribute propagation, with low risk but ABI/toolchain relevance for consumers that inspect function attrs.

## `sources/llvm-project/clang/test/CodeGen/defer-ts-musttail.c`
Purpose: negative test for experimental C23 `_Defer` with `[[clang::musttail]]`. Symbols `foo` and `bar` verify Clang rejects tail calls that would skip pending cleanups; study note is cleanup scheduling currently blocks musttail correctness.

## `sources/llvm-project/clang/test/CodeGen/defer-ts-nested-cleanups.c`
Purpose: checks nested `_Defer` blocks preserve `cleanup.dest.slot` correctly under optimized IR with lifetime intrinsics. Functions `f1` and `f2` depend on `g()` and carefully matched control-flow labels; integration role is cleanup-stack lowering correctness, with main risk being cleanup destination clobbering during nested deferred loops.

## `sources/llvm-project/clang/test/CodeGen/defer-ts-seh.c`
Purpose: verifies `_Defer` integrates with Windows SEH `__try/__finally` lowering. Function `f` and synthesized helper `?fin$0@0@f@@` exercise normal and exceptional paths through funclets; study note is the interaction between defer cleanups, `llvm.localaddress`, and SEH cleanup pads.

## `sources/llvm-project/clang/test/CodeGen/defer-ts.c`
Purpose: main feature test for C23 `_Defer`, covering ordering, nested scopes, returns, gotos, loops, VLAs, noreturn calls, statement expressions, and cleanup dispatch. Key symbols are the large set of functions (`f1`-`f3`, `ts_*`, `sequencing_*`, `vla`, `cleanup_*`, etc.) plus helper declarations `x`, `q`, `noreturn`; integration role is end-to-end cleanup lowering, with risks concentrated in control-flow joins, VLA stack restoration, and unreachable insertion points.

## `sources/llvm-project/clang/test/CodeGen/delete-null-pointer-checks.c`
Purpose: validates `-fno-delete-null-pointer-checks` preserves null checks and emits `null_pointer_is_valid` when appropriate. Symbol `null_check` is the probe; study note is this is optimization-policy coverage rather than semantic frontend testing.

## `sources/llvm-project/clang/test/CodeGen/denormalfpmode-f32.c`
Purpose: exhaustive matrix for `-fdenormal-fp-math` and `-fdenormal-fp-math-f32` attribute emission. Only `main` is emitted, but many RUN lines check combinations of `denormal_fpenv(...)`; integration role is command-line FP environment plumbing, with risk in precedence between global and `float:`-specific modes.

## `sources/llvm-project/clang/test/CodeGen/denormalfpmode.c`
Purpose: simpler denormal FP mode test for the non-`f32` flag. `main` is just an anchor; study note is default `ieee` intentionally omits the attribute, while non-default modes must appear on function attrs.

## `sources/llvm-project/clang/test/CodeGen/dependent-lib.c`
Purpose: checks `--dependent-lib=msvcrt` lowers differently on Windows vs non-Windows targets. No functional body beyond declaration `f`; integration role is metadata emission (`!llvm.linker.options` vs `!llvm.dependent-libraries`), relevant to driver/linker interoperability.

## `sources/llvm-project/clang/test/CodeGen/designated-initializers.c`
Purpose: large regression suite for C designated initializers across unions, anonymous members, overwritten string initializers, nested aggregates, flexible-ish anonymous layouts, and side-by-side union member overwrites. Symbols include many globals (`u`, `ds*`, `overwrite_string*`, `union_16644_instance_*`, `D`, `lab`) plus `test1/test2`; major risks are layout selection, last-writer-wins semantics, and anonymous-field path resolution.

## `sources/llvm-project/clang/test/CodeGen/disable-tail-calls.c`
Purpose: confirms `-fno-optimize-sibling-calls` prevents recursive tail-call optimization. Function `find` is the only probe; integration role is attribute/IR generation affecting later optimization legality.

## `sources/llvm-project/clang/test/CodeGen/distributed-thin-lto/cs-irpgo.c`
Purpose: end-to-end driver test for distributed ThinLTO with context-sensitive PGO generation. Only `main` exists; study note is the value is in the RUN pipeline (`clang`, `llvm-lto2`, `-fthinlto-index`), not source complexity.

## `sources/llvm-project/clang/test/CodeGen/distributed-thin-lto/memprof-pgho.cpp`
Purpose: end-to-end distributed ThinLTO test ensuring PGHO/memprof hot-cold allocation optimization coexists with alloc-token instrumentation. Symbols are `foo`, `main`, `memprof.yaml`, and special replacement call targets like `_Znam12__hot_cold_t`; risk is pass pipeline interference changing allocation call shapes.

## `sources/llvm-project/clang/test/CodeGen/dllexport-1.c`
Purpose: checks `__declspec(dllexport)` on const globals across MSVC vs non-Windows triples, including tentative definitions and extern initializer warning behavior. Symbols `x`, `y`, `z`, `main`; integration role is storage/export decoration correctness.

## `sources/llvm-project/clang/test/CodeGen/dllexport.c`
Purpose: comprehensive dllexport behavior test for globals and functions, redeclarations, inline functions, and precedence against `dllimport`. Important symbols are the `Global*`, `Precedence*`, `def`, `inlineFunc`, `redecl*`, `precedence*` families; study note is this is key Windows ABI coverage where redeclaration merging rules matter.

## `sources/llvm-project/clang/test/CodeGen/dllimport.c`
Purpose: comprehensive dllimport lowering test, including redeclarations, use-before-definition, inline behavior, GNU/MSVC differences, and optimization-level differences. Macros `USEVAR`/`USE` generate consumers; risk areas are whether import is preserved, dropped, or flipped on later definitions, especially across target variants.

## `sources/llvm-project/clang/test/CodeGen/dominating-store-infinite-cycle.c`
Purpose: regression for a codegen hang with multiple infinite goto cycles. Symbol `main` and global `a` are enough; integration role is CFG robustness, with study focus on IR formation despite unreachable cyclic regions.

## `sources/llvm-project/clang/test/CodeGen/dominating-store-to-return.c`
Purpose: checks return-slot initialization and optional lifetime intrinsic emission for dead locals. `main` allocates `foo` and `foo2` then returns immediately; risk is incorrect lifetime insertion around never-used allocas.

## `sources/llvm-project/clang/test/CodeGen/dostmt.c`
Purpose: verifies `do` statement lowering for `break`, `continue`, constant conditions, and comma expressions in loop conditions. Symbols `test0`-`test6`, `bar`, `test6f`; integration role is CFG formation correctness for structured loops.

## `sources/llvm-project/clang/test/CodeGen/dso-local-executable.c`
Purpose: wide target/config matrix for `dso_local` inference on executables, COFF/MinGW/Cygwin, TLS modes, `-fdirect-access-external-data`, PIE, static relocation, and `-fno-plt`. Symbols `baz`, `import_var`, `weak_bar`, `bar`, `foo`, `zed`, `thread_var`, `local_thread_var`; study note is this is ABI/linkage-heavy and sensitive to target-specific import/TLS models.

## `sources/llvm-project/clang/test/CodeGen/dwarf-format.c`
Purpose: tests `-gdwarf64` emits a `DWARF64` module flag and that `-gdwarf32` cancels it. `main` is a placeholder; integration role is debug-info format metadata emission.

## `sources/llvm-project/clang/test/CodeGen/dwarf-version.c`
Purpose: large matrix test for default and explicit DWARF versions across Linux, Darwin, Solaris, OpenBSD, Haiku, FreeBSD, Windows codeview/dwarf interactions, and AIX restrictions. `main` is inert; the important content is RUN-line target/config coverage and module flag expectations, with risk in target default drift.

## `sources/llvm-project/clang/test/CodeGen/dynamic-alloca-with-address-space.c`
Purpose: checks builtin dynamic allocas on AMDGPU/OpenCL targets, especially addrspace(5) stack objects and pointer casts under language modes. Function `allocas` uses `__builtin_alloca*`; study note is CL1.2/2.0 alter whether explicit `addrspacecast` is needed.

## `sources/llvm-project/clang/test/CodeGen/embed-bitcode-marker-with-nonzero-as.c`
Purpose: verifies `-fembed-bitcode=marker` works when globals live in nonzero address spaces, as in HIP/SPIRV-style device code. Symbol `foo` with `__attribute__((managed))` drives `@llvm.embedded.module`, `@llvm.cmdline`, and `@llvm.compiler.used` address-space casting.

## `sources/llvm-project/clang/test/CodeGen/emit-all-decls.c`
Purpose: checks `-femit-all-decls` forces emission of otherwise-unused internal declarations. Static `foo` is intentionally empty; integration role is declaration retention policy.

## `sources/llvm-project/clang/test/CodeGen/emit-summary-index.c`
Purpose: validates when ThinLTO/full LTO summaries are embedded in emitted bitcode, including unified LTO and re-emitting IR/bitcode. `main` is trivial; study note is the important artifact is the presence/absence of summary blocks, not runtime behavior.

## `sources/llvm-project/clang/test/CodeGen/empty-union-init.c`
Purpose: smoke test for initializing a struct containing an empty union. `columnMem` references static `nullMem = { {} }`; risk is crashing or mis-lowering empty aggregate initializers.

## `sources/llvm-project/clang/test/CodeGen/enable_if.c`
Purpose: verifies overload resolution/codegen picks the correct `overloadable`/`enable_if` candidate when taking function addresses or calling ambiguous overload sets. Symbols `foo`, `bar`, `baz`, `qux`, local `foo` in `test5`; integration role is mangling plus overload ranking, with a notable risk around secondary attributes like `pass_object_size`.

## `sources/llvm-project/clang/test/CodeGen/enum-bool.cpp`
Purpose: tests C++ enum and scoped-enum lowering when the underlying type is `bool`. Namespaces `A`-`D` compare normal and `: bool` enums; study note is ABI return type changes to `i1 zeroext` for bool-based enums.

## `sources/llvm-project/clang/test/CodeGen/enum.c`
Purpose: documents C vs C++ enum promotion differences in a compact optimization test. Static enum `z` and `main` prove one expression folds differently by language mode; integration role is semantic-to-IR constant folding correctness.

## `sources/llvm-project/clang/test/CodeGen/enum3.c`
Purpose: checks C23 enums with `_Atomic(int)` underlying type strip atomic semantics during lowering. Symbol `enum E` and function `test` show values move as plain `i32`; risk is accidentally preserving atomic load/store behavior.

## `sources/llvm-project/clang/test/CodeGen/epilog-unwind.c`
Purpose: verifies `-fwinx64-eh-unwindv2` mode becomes a module flag with disabled/best-effort/required encodings. `f` is a stub anchor; integration role is Windows EH metadata plumbing.

## `sources/llvm-project/clang/test/CodeGen/errno-tbaa.c`
Purpose: checks integer memory accesses get `!llvm.errno.tbaa` when TBAA is available and strict aliasing is on. `int_access` is the only function; study note is this is metadata-quality coverage for errno-aware optimization.

## `sources/llvm-project/clang/test/CodeGen/exact-div-expr.c`
Purpose: ensures pointer-difference-to-`long long` optimization lowers as arithmetic shift (`ashr`) instead of signed divide. `test` is tiny but ABI-relevant for pointer subtraction canonicalization.

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh-finally.c`
Purpose: extensive Windows SEH `__finally` lowering test covering normal/abnormal termination, labels, noreturn finally blocks, nested finally scopes, returns, and `__func__` capture. Important symbols are many user functions plus synthesized `?fin$...` helpers; risk is funclet shape, `llvm.localrecover` use, and duplicated emission of locals/labels inside finally bodies.

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh-leave.c`
Purpose: tests `__leave` semantics through `__except` and `__finally`, including nested mixed constructs. Symbols like `__leave_with___except*`, `__leave_with___finally*`, and nested cases validate jump targets and finally helper invocation; study note is `__leave` targets the enclosing `__try`, not inner handlers.

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh-nested-finally.c`
Purpose: regression that nested SEH finally helpers reuse the enclosing frame pointer instead of recomputing it. `main` is simple; integration role is correct helper chaining via `?fin$0@0@main@@` -> `?fin$1@0@main@@`.

## `sources/llvm-project/clang/test/CodeGen/exceptions-seh.c`
Purpose: primary SEH `__try/__except/__finally` lowering suite across x86/x64/ARM/MinGW, including filters, nested try blocks, `_exception_code`, captured locals, and return-value paths. Symbols `safe_div`, `filter_expr_capture`, `nested_try`, `basic_finally`, `except_return`, `exception_code_in_except`, etc. are central; risks are personality/filter ABI differences and proper local recovery in helper/filter functions.

## `sources/llvm-project/clang/test/CodeGen/exceptions-strictfp.c`
Purpose: ensures strict floating-point attributes survive on functions and `invoke` sites when exceptions and blocks are enabled. Symbols `test1`, `test2`, helper decls, and strictfp attribute checks matter; integration role is interaction between EH lowering and constrained FP policy.

## `sources/llvm-project/clang/test/CodeGen/exceptions.c`
Purpose: generic exception/block codegen test for Apple Itanium EH and ARM SjLj EH, focused on `invoke` and landingpad generation around block captures. `test1` and `test2` are minimal probes; study note is personality choice varies by target/exception model.

## `sources/llvm-project/clang/test/CodeGen/excess-embed-data.c`
Purpose: checks C23 `#embed` excess data handling inside arrays and structs. `cases` uses `#embed __FILE__` in multiple initializers; integration role is constant synthesis and memcpy vs element-store selection, with risk around truncation/fill behavior.

## `sources/llvm-project/clang/test/CodeGen/exprs-strictfp.c`
Purpose: verifies strict FP comparison lowering uses constrained intrinsics with AST-derived exception metadata. `eMaisUma` is the only function; study note is the pragma-local strictness must override global defaults.

## `sources/llvm-project/clang/test/CodeGen/exprs.c`
Purpose: broad expression codegen regression suite covering `sizeof`/`alignof` on functions/void, pointer arithmetic, varargs promotion, statement expressions, no-op lvalue casts, vector-ish member access, `__func__`, incomplete types, and many historic crash cases. Symbols `test` through `f20` plus globals `x/y/t1/t2` make this a semantic stress file; risk is accidental folding, incorrect lvalue/rvalue treatment, or missed side effects.

## `sources/llvm-project/clang/test/CodeGen/ext-int-cc.c`
Purpose: massive ABI matrix for `_BitInt` parameter and return passing across many targets. Symbols `ParamPassing*` and `ReturnPassing*` functions are just ABI probes; integration role is highly backend-relevant calling convention coverage, with risks in indirect/direct passing thresholds, sign extension, byval/sret, and target-specific peculiarities.

## `sources/llvm-project/clang/test/CodeGen/ext-int-sanitizer.cpp`
Purpose: verifies UBSan instrumentation for `_BitInt` with bounds, enum, float-cast overflow, truncation, sign change, divide-by-zero, shifts, and overflow checks. Functions like `Bounds`, `Enum`, `FloatOverflow`, `UIntTruncation`, `SignedIntegerOverflow`, `UnsignedIntegerOverflow` matter; study note is sanitizer lowering must understand arbitrary-width integer trunc/extend semantics.

## `sources/llvm-project/clang/test/CodeGen/ext-int.c`
Purpose: wide functional test for `_BitInt` layout, VLAs, `_Generic`, `offsetof`, size-1 integers, large-width structs, varargs, pointer arithmetic, globals, and bit-fields. Important symbols include `GlobSize1`, `GenericTest`, `VLATest`, `Size1*`, and conditional large-width functions like `foo`, `bar`, `foobar`, `bitField`; risks center on storage layout/alignment and correct trunc/sext/zext around non-power-of-two widths.

## `sources/llvm-project/clang/test/CodeGen/ext-vector-bool-read.cpp`
Purpose: regression for assigning into an `ext_vector_type(32)` of `bool` without crashing IR construction. Global `v32b` and functions `test1/test2` check bitcast `<32 x i1>` pack/unpack behavior; study note is bool vectors are stored as packed integers here.

## `sources/llvm-project/clang/test/CodeGen/ext-vector-indexing.c`
Purpose: checks vector swizzle subobject indexing like `va.hi[0]`. Symbol `float4` and function `test` validate correct GEP into the upper half of the vector-backed storage.

## `sources/llvm-project/clang/test/CodeGen/ext-vector-member-alignment.c`
Purpose: verifies packed/aligned struct members holding ext vectors still use the requested alignment in loads/stores and element updates. Symbols `struct1`, `x`, `f`, `func`; integration role is vector aggregate ABI/layout correctness.

## `sources/llvm-project/clang/test/CodeGen/ext-vector.c`
Purpose: comprehensive ext-vector feature test for literals, swizzles, splats, scalar/vector arithmetic, comparisons, ternaries, rgba naming, and extraction/insertion. Types `float4`, `float2`, `int4`, `uint4`, `char16`, `float16` and functions `test1`-`test17`, `test_rgba` form the coverage surface; risk is incorrect `shufflevector`, signed/unsigned comparison, or scalar broadcast lowering.

## `sources/llvm-project/clang/test/CodeGen/extend-arg-64.c`
Purpose: tests `-fextend-arguments=64` on supported targets for varargs and K&R-style calls. Symbols `vararg`, `knr`, globals of many integer/FP widths, and `test`; integration role is ABI argument promotion, with risk in sign/zero extension policy and unsupported-target no-op behavior.

## `sources/llvm-project/clang/test/CodeGen/extend-variable-liveness-except.cpp`
Purpose: checks `-fextend-variable-liveness` emits `llvm.fake.use` in EH regions, including catch blocks. `foo`, `bar`, and catch locals `l/m` validate placement/order; study note is fake uses should reflect lexical scope boundaries even through exceptions.

## `sources/llvm-project/clang/test/CodeGen/extend-variable-liveness-wide-scalar.cpp`
Purpose: verifies fake-use support for wide scalar `__int128` parameters. `foo(__int128)` just calls `bar()`, and the key integration point is that `llvm.fake.use(i128 ...)` is emitted without narrowing.

## `sources/llvm-project/clang/test/CodeGen/extend-variable-liveness.c`
Purpose: baseline fake-use placement test at lexical block ends and function exit. Globals `glob_i/glob_c/glob_f` and `foo(int)` cover nested scopes; risk is emitting fake uses too early/late, which affects debug/live-range quality.

## `sources/llvm-project/clang/test/CodeGen/extern-block-var.c`
Purpose: trivial smoke test that block-scope `extern` variable declarations codegen normally. `f` reads `a`; integration role is frontend declaration scope handling.

## `sources/llvm-project/clang/test/CodeGen/extern-inline.c`
Purpose: checks GNU89 `extern inline` semantics when later redefined, including static redefinition. Symbols `f`, `f2`, `g/g2`, `h/h2`; study note is callers should target the actual out-of-line definition, not the initial inline body.

## `sources/llvm-project/clang/test/CodeGen/extern-weak.c`
Purpose: confirms weak/weak_import functions emit `extern_weak` and remain backend-compilable. Symbol `foo` varies by platform macro, and `bar` calls it; integration role is linkage lowering.

## `sources/llvm-project/clang/test/CodeGen/fake-use-determinism.c`
Purpose: checks deterministic ordering of multiple `llvm.fake.use` calls. `foo(int i, int j, int k)` loops on `l` and the test asserts the order `k`, `j`, `i`; study note is stability matters for reproducible IR/tests.

## `sources/llvm-project/clang/test/CodeGen/fake-use-lambda.cpp`
Purpose: regression that fake-use emission works inside orphan and nested lambdas without crashes. Symbols are `S::a`’s lambda and `func`’s lambda; integration role is C++ lambda frame/live-range handling.

## `sources/llvm-project/clang/test/CodeGen/fake-use-landingpad.c`
Purpose: ensures fake-use insertion does not force EH landingpads when exceptions are enabled. `foo(int)` only calls `bar(a)`; risk is treating `llvm.fake.use` as throwing or EH-relevant.

## `sources/llvm-project/clang/test/CodeGen/fake-use-noreturn.cpp`
Purpose: checks function-level fake uses still appear when control flow contains nested early returns and no trailing “normal” insertion point. Symbols `foo(int)` and `C::bar(int)` are minimal CFG regressions.

## `sources/llvm-project/clang/test/CodeGen/fake-use-sanitizer.cpp`
Purpose: regression for interaction between fake uses and UBSan null checks, especially references declared after early returns. `foo()` with `va`/`vb` shows fake uses should only appear on reachable declaration paths, and sanitizer checks should not instrument fake-use arguments.

## `sources/llvm-project/clang/test/CodeGen/fake-use-scalar.c`
Purpose: verifies fake uses are limited to scalar or small-scalarizable variables, excluding volatile and large aggregates. `foo` declares `BigAggr`, `SmallAggr`, arrays, locals, and params; study note is LLVM IR type shape governs fake-use eligibility.

## `sources/llvm-project/clang/test/CodeGen/fake-use-this.cpp`
Purpose: checks mode `-fextend-variable-liveness=this` emits a fake use only for `this`. `C::test` computes `res`, calls `bar()`, then returns; integration role is fine-grained fake-use policy.

## `sources/llvm-project/clang/test/CodeGen/fake-use-while.c`
Purpose: regression for emitting fake uses when a `while` body can return and leaves no insertion point afterward. `foo` is tiny; risk is assertion failure during cleanup/fake-use placement.

## `sources/llvm-project/clang/test/CodeGen/fallow-runtime-check-skip-hot-cutoff.c`
Purpose: validates option parsing and behavioral thresholding for `-fallow-runtime-check-skip-hot-cutoff`. `main` returns `__builtin_allow_runtime_check("foo")`; integration role is frontend option validation plus builtin lowering policy.

## `sources/llvm-project/clang/test/CodeGen/fast-math.c`
Purpose: smoke test that `-ffast-math -ffp-contract=fast` marks FP ops with `fast`. Globals `f0/f1/f2` and `foo` are simple anchors; study note is this is flag-to-IR FMF propagation.

## `sources/llvm-project/clang/test/CodeGen/fat-lto-objects-cfi.cpp`
Purpose: verifies FatLTO embedded objects coexist with CFI passes and that cleaned IR no longer contains `llvm.type.test`/`llvm.type.checked.load` in final codegen. The split-file sources `a.cpp` and `b.cpp` probe indirect CFI via function pointers and virtual dispatch; risk is pass ordering between FatLTO cleanup and CFI lowering.

## `sources/llvm-project/clang/test/CodeGen/fat-lto-objects.c`
Purpose: end-to-end test for `-ffat-lto-objects` across full/thin/unified LTO, split-LTO units, ELF/COFF section names, and equivalence with normal LTO-emitted bitcode. Symbols `foo` and `test` are trivial; integration role is object-section embedding and module-flag configuration, not runtime codegen behavior.

## `sources/llvm-project/clang/test/CodeGen/fentry.c`
Purpose: checks `-pg -mfentry` adds `"fentry-call"="true"` only where instrumentation is allowed. Symbols `foo` and `no_instrument`; integration role is profiling/instrumentation attribute emission.

## `sources/llvm-project/clang/test/CodeGen/ffp-contract-fast-honor-pramga-option.cpp`
Purpose: verifies `-ffp-contract=fast-honor-pragmas` yields `contract` FMF in basic mul-add/sub patterns. Functions `fp_contract_1`-`fp_contract_5` are straightforward probes; study note is this mode keeps contraction available while still allowing pragma overrides elsewhere.

## `sources/llvm-project/clang/test/CodeGen/ffp-contract-fast-option.cpp`
Purpose: same family as above, but for plain `-ffp-contract=fast`. Functions `fp_contract_1`-`fp_contract_4` ensure fused-contract-capable IR rather than explicit `llvm.fmuladd`.

## `sources/llvm-project/clang/test/CodeGen/ffp-contract-fhp-pragma-override.cpp`
Purpose: tests how local and file-scope `#pragma STDC FP_CONTRACT` / `#pragma clang fp contract(...)` override `-ffp-contract=fast-honor-pragmas`. Many `fp_contract_*` functions cover `on/off/default/fast`; risk is pragma state leakage across scopes or wrong lowering choice between plain ops, `contract` ops, and `llvm.fmuladd`.

## `sources/llvm-project/clang/test/CodeGen/ffp-contract-option.c`
Purpose: option matrix for `-ffp-contract`, `-ffast-math`, `-fno-fast-math`, `-ffp-model`, and strict mode. `mymuladd` is the anchor; integration role is exact FMF/constrained-intrinsic choice, with risk in precedence when multiple FP policy flags collide.

## `sources/llvm-project/clang/test/CodeGen/ffp-model.c`
Purpose: broader FP-model matrix, including vectors and matrix types under `-ffp-model={fast,aggressive,precise,strict}` and `-fenable-matrix`. Functions `mymuladd`, `my_vec_muladd`, `my_m21_muladd`, `my_m22_muladd` verify scalar/vector/matrix paths receive the same policy lowering.

## `sources/llvm-project/clang/test/CodeGen/finite-math.c`
Purpose: checks individual fast-math-like flags (`-menable-no-infs`, `-menable-no-nans`, `-fno-signed-zeros`, `-freciprocal-math`, `-mreassociate`) map to the expected per-op FMF. `foo` on globals `f0/f1/f2` is the sole probe.

## `sources/llvm-project/clang/test/CodeGen/fixed-point-tbaa.c`
Purpose: validates TBAA metadata tagging for fixed-point `_Fract`/`_Accum` and saturated variants. Functions `sfract`, `fract`, `lfract`, `saccum`, `accum`, `laccum` plus metadata checks cover signedness, width, and saturation; study note is this matters for alias analysis precision on fixed-point types.

## `sources/llvm-project/clang/test/CodeGen/fixup-depth-overflow.c`
Purpose: regression for EH-scope fixup depth overflow with many gotos to a not-yet-emitted label. Macro-generated `M1000` expansion in `f` stresses CFG bookkeeping; risk is bogus cleanup threading or integer overflow in internal fixup stacks.

## `sources/llvm-project/clang/test/CodeGen/flatten.c`
Purpose: checks `__attribute__((flatten))` inlines eligible callees but still respects `noinline`. Symbols `f`, `ni`, `g`, `h`; integration role is attribute-driven inlining policy reflected in IR.

## `sources/llvm-project/clang/test/CodeGen/flexible-array-init.c`
Purpose: extensive initializer/layout suite for flexible array members and similar trailing arrays in structs/unions, including packed/aligned layouts, anonymous unions, named initializers, and empty initializations. Many globals (`a`-`i_f`, `empty_struct*`, `*_union*`) matter; risk is object size computation and distinguishing real flexible members from fixed-size trailing arrays.

## `sources/llvm-project/clang/test/CodeGen/flexible-array-init.cpp`
Purpose: C++ counterpart for flexible-array-like anonymous unions with static storage. Globals `u`, `u0`, `z`, `z0`, and `keep` validate type shape and retention rules for anonymous unions in C++.

## `sources/llvm-project/clang/test/CodeGen/flip-dllimport.c`
Purpose: regression that a previously used `dllimport` declaration flips correctly to an emitted local definition. `g` uses `f`, then `f` is defined; integration role is redeclaration merging for Windows import/export semantics.

## `sources/llvm-project/clang/test/CodeGen/flt_eval_macro.cpp`
Purpose: tests `__FLT_EVAL_METHOD__` and actual arithmetic widening under `source`, `double`, and `extended` evaluation modes, including target defaults like AIX PPC. Symbols `getFEM` and `func`; risk is mismatch between macro value and emitted arithmetic precision/truncation.

## `sources/llvm-project/clang/test/CodeGen/fmaxfmin-invalid-arguments-type.c`
Purpose: negative semantic test ensuring `fminimum_num*`/`fmaximum_num*` reject incompatible pointer arguments. Symbols `fmin1`-`fmax3`; integration role is diagnostics, not IR behavior.

## `sources/llvm-project/clang/test/CodeGen/fold-const-declref.c`
Purpose: regression that a const initialized from a non-ICE expression path does not crash constant folding/IR generation. `main` triggers expected warnings via `__max / 0`; study note is this is about safe handling of declrefs during folding.

## `sources/llvm-project/clang/test/CodeGen/forceinline.c`
Purpose: checks MSVC `__forceinline` causes elimination of the call to `foo` while preserving the underlying `bar` call. `i_want_bar` is the real probe; integration role is frontend inlining attribute emission.

## `sources/llvm-project/clang/test/CodeGen/fp-atomic-ops.c`
Purpose: verifies `__atomic_fetch_add/sub` on floating-point pointers lower to `atomicrmw fadd/fsub` when the target supports them. Function `test` covers float and optionally double across several targets; risk is target capability mismatches for FP atomics.

## `sources/llvm-project/clang/test/CodeGen/fp-contract-fast-pragma.cpp`
Purpose: tests `#pragma clang fp contract(fast/off)` and template/file-scope propagation, both in normal and strict-FP modes. Functions `fp_contract_1`-`fp_contract_8`, `template_muladd`, and template class `fp_contract_4` cover statement scope, template instantiation, builtin sqrt, and pragma stacking; study note is this is one of the richer contraction-state propagation tests.

## `sources/llvm-project/clang/test/CodeGen/fp-contract-on-asm.c`
Purpose: backend-visible test that `#pragma STDC FP_CONTRACT ON` enables fused multiply-add assembly on AArch64, while default code stays split. Functions `fma_test1` and `fma_test2` are small but directly validate machine-code consequences of frontend FP contract state.
