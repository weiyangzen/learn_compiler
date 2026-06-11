## `sources/llvm-project/clang/test/CodeGen/voidptr-vaarg.c`
WebAssembly-focused IR regression for `emitVoidPtrVAArg` lowering, using `__builtin_va_arg` over scalars, small/large aggregates, empty structs, vectors, bitfields, and alignment-changing sequences. Key symbols are the helper structs/types (`one_int_t`, `two_double_t`, `v128_t`, `BF`) and the `wasm32-unknown-unknown` RUN line; integration role is validating direct vs indirect vararg fetch, slot post-increment, and `llvm.ptrmask` alignment fixups, with brittleness risk from exact IR shape and target ABI assumptions.

## `sources/llvm-project/clang/test/CodeGen/volatile-1.c`
Broad C volatile semantics regression that checks when loads/stores, `memcpy`, compound assignment, casts, complex accesses, comma/conditional expressions, and GNU extensions preserve volatility in IR. Important globals are volatile scalars/aggregates (`i`, `ci`, `a`, etc.); integration role is front-end lvalue/rvalue conversion and volatile codegen correctness, and the comments already flag intentional divergence and known miscompilations as study hotspots.

## `sources/llvm-project/clang/test/CodeGen/volatile-2.c`
Small Darwin/x86_64 test for volatile `_Complex float` conversion and self-assignment. It depends only on Clang complex lowering and FileCheck; its role is verifying paired volatile real/imag loads and stores, with risk that alignment or aggregate lowering changes could invalidate exact instruction order.

## `sources/llvm-project/clang/test/CodeGen/volatile-complex.c`
Targeted alignment regression for volatile complex globals, including overaligned `aligned(32)` variants. Key symbols are `cf`, `cd`, `cf32`, `cd32`; integration role is ensuring front-end/IR alignment is correct for base and imag-part accesses, with study value in how only the first component inherits the stronger object alignment.

## `sources/llvm-project/clang/test/CodeGen/volatile.c`
Cross-target volatile load/store test covering plain objects, pointers, arrays, nested structs, bitfields, vectors, ext-vectors, aggregate copies, and compound ops under AArch64, x86_64, and MS ABI. The key configuration is multiple RUN triples and check prefixes (`CHECK-IT`, `CHECK-MS`); integration role is target-sensitive object access lowering, and the main risk is backend-dependent bitfield access width making checks fragile.

## `sources/llvm-project/clang/test/CodeGen/volatile.cpp`
C++ volatile-cast regression ensuring `const_cast`/`static_cast` to volatile references on scalars, aggregates, and `_Complex float` generate volatile IR accesses even under `-O2`. Important symbols are `agg`, `cf`, `vt`, `vol`; integration role is C++ expression classification plus volatile store/load formation, with the last unchecked `vt = const_cast<int&>(vol)` line serving as a likely study point for non-volatile access through casted reference.

## `sources/llvm-project/clang/test/CodeGen/wasm-fp16.c`
WebAssembly64 codegen test for native `__fp16` argument/return and memory operations under `-fnative-half-arguments-and-returns`, including pre/post inc/dec and TBAA metadata. Key items are global `g`, functions converting between `i16` and `half`, and the metadata checks; integration role is ABI lowering plus typed memory access correctness, with brittleness from exact TBAA node spelling and unoptimized IR shape.

## `sources/llvm-project/clang/test/CodeGen/wchar-const.c`
Portable literal-width regression that checks wide string constants use target `wchar_t` element width (`i16` on Win32, `i32` on Darwin). It relies on `__WCHAR_TYPE__`, local `wchar_t` typedef logic, and `foo(L"...")`; integration role is front-end constant emission and target type mapping, with minimal runtime logic.

## `sources/llvm-project/clang/test/CodeGen/wchar-size.c`
Module-flag test ensuring `wchar_size` metadata is emitted only when `-fwchar-type` overrides the target default. The important configuration is the contrast between default triples and the override run; integration role is LLVM module flag emission, and the main risk is any future change to when Clang chooses to emit explicit size metadata.

## `sources/llvm-project/clang/test/CodeGen/weak-incomplete.c`
Minimal regression for weak references to incomplete types, checking only one `extern_weak` appears. Key symbols are forward-declared `struct S`, weak `foo1`, and function pointer `foo2`; integration role is symbol/linkage formation rather than executable semantics.

## `sources/llvm-project/clang/test/CodeGen/weak_constant.c`
Interposability test distinguishing `weak` from `selectany` constants under optimization. `x` must remain load-based while `y` can be constant-folded; integration role is linkage-driven IPO/constant-propagation behavior, and the risk is optimizer changes that blur the intended distinction.

## `sources/llvm-project/clang/test/CodeGen/whilestmt.c`
Smoke test for basic `while(1)` lowering with infinite loops, `break`, and `continue`. The functions `foo` through `foo4` exercise control-flow graph generation; integration role is structural IR emission, with little ABI content and low brittleness beyond “compiles cleanly.”

## `sources/llvm-project/clang/test/CodeGen/win-fp128.c`
Windows GNU ABI regression for `__float128` return, argument passing, and varargs. Important symbols are `fp128_ret`, `fp128_args`, `fp128_vararg`; integration role is target ABI lowering to `<2 x i64>` and vararg fetch of `fp128`, with study value in contrasting GNU support vs MSVC non-support.

## `sources/llvm-project/clang/test/CodeGen/win64-i128.c`
Companion ABI test for `i128` (`mode(TI)`) on Windows GNU and MSVC triples. It verifies both ABIs pass/return via pointers and that varargs load `i128`; integration role is large-integer ABI normalization across Windows targets, with risk if backend calling convention rules change.

## `sources/llvm-project/clang/test/CodeGen/windows-itanium.c`
Name-mangling and calling-convention smoke test for the Windows Itanium ABI in both C and C++. The only symbol is `function`; integration role is front-end mangling/linkage selection, and the test is intentionally tiny and brittle only to spelling.

## `sources/llvm-project/clang/test/CodeGen/windows-on-arm-dllimport-dllexport.c`
Thumbv7 Windows test for `dllimport`/`dllexport` annotations on globals and functions, also checking `arm_aapcs_vfpcc` with hard-float. Key symbols are `export_int`, `import_int`, `export_implemented_function`, `import_function`; integration role is attribute-to-IR mapping, with ABI sensitivity to target/triple flags.

## `sources/llvm-project/clang/test/CodeGen/windows-on-arm-stack-probe-size.c`
Attribute emission test for `"stack-probe-size"` on Windows ARM based on `-mstack-probe-size`. The function allocates a 4096-byte buffer to trigger relevant codegen context; integration role is target-function attribute selection, and the notable edge is that default/4096 should omit the explicit attribute.

## `sources/llvm-project/clang/test/CodeGen/windows-on-arm-tls-support.c`
Syntax-only acceptance test for `__declspec(thread)` on Thumb Windows. It has no IR checks; integration role is semantic acceptance of TLS declarations for that target, and study value is just that the feature is supported without diagnostics.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCatchDotDotDot.cpp`
Large SEH/C++ EH interop regression under `-fasync-exceptions -fcxx-exceptions -fms-extensions`, checking `catch(...)`, nested throws, and `__try/__except` interaction. Key symbols are `crash`, `bar`, `main`, `NullPtr`, and the checked `llvm.seh.try/scope` intrinsics; integration role is funclet formation and async exception unwinding, with high brittleness because exact EH IR structure is heavily target- and optimizer-dependent.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCatchReturn.cpp`
Focused SEH regression for a `catch(...) { return; }` path and an unreachable-after-`noreturn` destructor scope. `foo`, `qux`, `bar`, and `baz` exercise whether `llvm.seh.scope.begin/end` are emitted only where needed; integration role is cleanup generation, with study notes around intentional omission of `scope.end` on unreachable paths.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppCondiTemps.cpp`
Complex Windows SEH test covering temporary object lifetimes from conditional expressions, pass-by-value ABI temps, and return-by-value temps with inheritance. Key classes `B1/B2/B3` and functions `bar`, `goo`, `main` validate scope begin/end placement around constructors/destructors; integration role is object lifetime + EH cleanup scheduling, with risk from exact call ordering assumptions.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-CppDtors01.cpp`
Destructor-unwinding regression for multiple stack objects under async SEH. `crash` builds `A/B/C` objects and faults after each; integration role is verifying nested cleanup scopes and `__try/__except` unwinding, with study notes on the direct link between object creation order and emitted `seh.scope` nesting.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-EHa-TryInFinally.cpp`
Extensive SEH test for nested `__try/__finally`, `_abnormal_termination()`, early `return`, heap object lifetimes, and finally blocks with/without C++ objects. Key symbols are `main`, `foo`, `bar`, `foo1`, `seh_finally_no_obj`, `seh_finally_with_obj`, plus generated `fin$...` helpers; integration role is abnormal-exit bookkeeping and interaction between SEH tries and C++ cleanup scopes, with very high IR-shape fragility.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-abnormal-exits.c`
Regression for `AbnormalTermination()` semantics in a `__finally` that is exited via `continue`, `goto`, `__leave`, and `return`. The function `seh_abnormal_exits` is the whole test; integration role is correct propagation of cleanup destination state into the finally helper.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-arg-capture-crash.cpp`
Crash/regression test for capturing by-value function arguments into SEH filter helpers using `llvm.localescape/localrecover`, with two ABI shapes (`span_a` coerced in-register, `span_b` indirect). Integration role is frame recovery for filter expressions; the study point is how parameter ABI decides whether the filter reconstructs a value or loads a spilled pointer.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-async-exceptions.cpp`
Small async-exception regression ensuring a default-argument temporary with destructor does not incorrectly introduce SEH scope intrinsics around a simple call. `PrintfArg` and `devif_Warning` are the relevant symbols; integration role is avoiding over-eager cleanup funclets for ordinary calls.

## `sources/llvm-project/clang/test/CodeGen/windows-seh-filter-inFinally.c`
SEH filter-in-finally regression checking `llvm.eh.recoverfp/localrecover` can access outer locals from a filter nested inside a finally helper. `main` and the generated `fin$...` helper form the scenario; integration role is correct frame recovery across nested SEH regions.

## `sources/llvm-project/clang/test/CodeGen/windows-struct-abi.c`
Windows i686 struct ABI test for small homogeneous float aggregates. `return_f1/f2/f4` and `receive_f1/f2/f4` verify when structs are scalarized into integer/float returns/params versus `sret`; integration role is ABI lowering thresholds, with clear study value in the transition from 2-float direct return to 4-float indirect return.

## `sources/llvm-project/clang/test/CodeGen/windows-swiftcall.c`
Comprehensive Windows `swiftcall` ABI test covering indirect results, `swiftself`, `swifterror`, small/large aggregates, unions, vectors, and legalization splits. The `TEST(TYPE)` macro generates return/take/call-triplets for many types; integration role is Clang ABI lowering for Swift interop, and the main risk is exact aggregate decomposition and alignment-sensitive IR checks.

## `sources/llvm-project/clang/test/CodeGen/wmemchr.c`
Builtin lowering test for `__builtin_wmemchr` on Win32, expecting an explicit IR loop rather than library call. Key dependencies are `size_t`, `wchar_t`, and control-flow PHIs; integration role is libc builtin expansion, with brittleness from exact block structure.

## `sources/llvm-project/clang/test/CodeGen/wmemcmp.c`
Similar builtin-lowering regression for `__builtin_wmemcmp`, checking unsigned element comparisons and tri-state result formation. Integration role is front-end expansion to loop/PHI IR, and the study note is that comparisons are `ugt/ult` on `i16`, matching `wchar_t` semantics for the target.

## `sources/llvm-project/clang/test/CodeGen/wrapv-lshr-sanitize.c`
Sanitizer interaction test ensuring `-fwrapv` suppresses shift-base UBSan instrumentation for `a << b`. The single function `lsh_overflow` validates plain `shl` emission; integration role is option precedence between signed-overflow semantics and sanitizer insertion.

## `sources/llvm-project/clang/test/CodeGen/writable-strings.c`
Very small front-end test for `-fwritable-strings`, allowing string literals to initialize `char *` and be mutated. It mostly checks compile-time acceptance/IR emission; the obvious risk is target-independent but semantically dangerous writable-literal behavior.

## `sources/llvm-project/clang/test/CodeGen/x64-microsoft-arguments.cpp`
MS x64 ABI regression for passing/returning non-trivially-copyable or reference-containing aggregates directly/indirectly. Key structs `S1`–`S6` exercise references, nested references, deleted/defaulted assignment operators; integration role is C++ record classification for Microsoft ABI, with study value in seeing that “reference member” forces indirect return even for tiny records.

## `sources/llvm-project/clang/test/CodeGen/x86-hreset-intrin.c`
Intrinsic mapping test for `_hreset` from `<immintrin.h>`, expecting inline asm with the `hreset` mnemonic and `ax` constraint. Integration role is builtin-to-IR lowering for a target feature-gated x86 instruction.

## `sources/llvm-project/clang/test/CodeGen/x86_32-align-linux.c`
Vararg alignment regression on 32-bit x86 for vector types `__m128`, `__m256`, `__m512`, checking `llvm.ptrmask` alignment to 16/32/64 bytes and that callers pass vector varargs directly. Integration role is `va_arg` lowering under different vector widths; the main risk is backend or frontend changes in vector ABI/alignment policy.

## `sources/llvm-project/clang/test/CodeGen/xcore-abi.c`
XCore-specific ABI and builtin regression: verifies type sizes/alignments, constant section placement, varargs lowering for scalars/aggregates/arrays, several `__builtin_xcore_*` intrinsics, and character signedness. Important dependencies are target registration, `<stdarg.h>`, and section `.cp.rodata`; integration role is target ABI + builtin mapping, with especially useful study notes in the vararg cases for nonstandard aggregate passing.

## `sources/llvm-project/clang/test/CodeGen/xcore-abi.cpp`
C++ companion to the XCore ABI test, mainly checking that C++ constants are not forced into `.cp.rodata` and that a destructor-bearing object does not trigger the historical null `VarDecl*` crash. Integration role is target-specific global emission logic under C++ semantics.

## `sources/llvm-project/clang/test/CodeGen/xcore-stringtype.c`
Metadata-generation test for XCore “typestrings” across builtins, qualifiers, pointers, arrays, recursive structs/unions, enums, and redeclarations. The visible symbols mostly exist to cause type encodings; integration role is emitting `!xcore.typestrings` ABI metadata, with risk from exact encoding-string format and unsupported types intentionally omitted.

## `sources/llvm-project/clang/test/CodeGen/xcore-unused-inline.c`
Crash-prevention test ensuring an unused inline function on XCore neither crashes codegen nor forces emission. Integration role is dead-function handling in a target with special metadata/ABI behavior.

## `sources/llvm-project/clang/test/CodeGen/xfail-alloc-align-fn-pointers.cpp`
Explicit XFAIL reproducer for crashes around `alloc_align` applied to function-pointer and member-function-pointer types. It has no behavioral assertions beyond “currently crashes”; study note is that the unsupported attribute placement is the real regression surface.

## `sources/llvm-project/clang/test/CodeGen/xray-always-emit-customevent.cpp`
XRay bundle test showing `-fxray-always-emit-customevents` preserves `llvm.xray.customevent` even inside `[[clang::xray_never_instrument]]` functions. Integration role is option-controlled builtin retention independent of normal function instrumentation policy.

## `sources/llvm-project/clang/test/CodeGen/xray-always-emit-typedevent.cpp`
Typed-event analogue of the prior test, forcing emission of `llvm.xray.typedevent` inside a never-instrumented function. The core dependency is XRay typed-event lowering.

## `sources/llvm-project/clang/test/CodeGen/xray-always-instrument.cpp`
Attribute-list file parsing regression: external allowlists should mark matching functions as `"xray-always"` unless overridden by source attribute `xray_never_instrument`. `foo`, `bar`, `baz` are minimal probes; integration role is merging CLI attr-list policy with source annotations.

## `sources/llvm-project/clang/test/CodeGen/xray-attr-list.cpp`
Similar XRay attr-list test but with both `[always]` and `[never]` sections in one file and explicit source attributes overriding file matches. Integration role is precedence handling among external lists and source-level attributes.

## `sources/llvm-project/clang/test/CodeGen/xray-attributes-noxray-supported.cpp`
Checks that `[[clang::xray_never_instrument]]` still materializes the LLVM attribute even when XRay instrumentation is otherwise off, while `xray_always_instrument` does not. This is about attribute preservation across unsupported/default-off configurations.

## `sources/llvm-project/clang/test/CodeGen/xray-attributes-skip-entry-exit.cpp`
Bundle-specific regression ensuring function-only entry or exit instrumentation adds `"xray-skip-exit"` or `"xray-skip-entry"` respectively. The lone function `justAFunction` isolates attribute synthesis logic.

## `sources/llvm-project/clang/test/CodeGen/xray-attributes-supported.cpp`
Positive XRay support test across many triples, verifying both `"xray-always"` and `"xray-never"` attributes appear when instrumentation is enabled. Integration role is target support matrix coverage rather than event lowering.

## `sources/llvm-project/clang/test/CodeGen/xray-customevent.cpp`
Event-lowering test showing custom events are emitted only in instrumented functions and along both conditional branches when present. Key functions are `alwaysInstrument`, `neverInstrument`, `conditionalInstrument`; integration role is builtin gating by effective XRay instrumentation state.

## `sources/llvm-project/clang/test/CodeGen/xray-function-groups.cpp`
Tests deterministic partitioning of functions into XRay function groups and how that maps to `"xray-never"` unless explicitly always/never annotated. `foo`, `bar`, `yarr`, `always`, `never` are the probes; study value is in group selection affecting only unannotated functions.

## `sources/llvm-project/clang/test/CodeGen/xray-function-index.c`
Assembly-level regression for emitting the `xray_fn_idx` section unless `-fno-xray-function-index` is used. Integration role is backend object-section emission rather than IR attributes.

## `sources/llvm-project/clang/test/CodeGen/xray-global-init.cpp`
Checks that the synthesized global initializer function itself receives the configured XRay instruction-threshold attribute. Integration role is propagating instrumentation policy to compiler-generated startup code.

## `sources/llvm-project/clang/test/CodeGen/xray-ignore-loops.cpp`
Simple attribute propagation test for `-fxray-ignore-loops`. The function body is trivial; the point is that the LLVM function attributes include `"xray-ignore-loops"`.

## `sources/llvm-project/clang/test/CodeGen/xray-imbue-arg1.cpp`
XRay attr-list extension test where an allowlist entry carries `=arg1`, producing both `"xray-always"` and `"xray-log-args"="1"` on the matched function. Integration role is parsing richer attr-list payloads.

## `sources/llvm-project/clang/test/CodeGen/xray-instruction-threshold.cpp`
Basic regression verifying the global `-fxray-instruction-threshold=1` becomes a function attribute on ordinary functions but not on explicitly `xray_never_instrument` ones. Integration role is option-to-attribute lowering.

## `sources/llvm-project/clang/test/CodeGen/xray-instrumentation-bundles.cpp`
Combinatorial bundle test for `function`, `custom`, `typed`, `function-entry`, and `function-exit` options, checking both builtin retention and function attributes. `alwaysInstrument` is the sole probe; this is the central integration test for XRay bundle composition, with obvious brittleness from many orthogonal options sharing one IR shape.

## `sources/llvm-project/clang/test/CodeGen/xray-log-args.cpp`
Regression ensuring `[[clang::xray_log_args(1)]]` only takes effect when paired with effective instrumentation (`foo` yes, `bar` no). Integration role is validating source-attribute constraints rather than event lowering.

## `sources/llvm-project/clang/test/CodeGen/xray-never-instrument.cpp`
Allowlist/attr-list test for external never-instrument matching, while preserving explicit source `xray_always_instrument`. It mirrors the always-instrument test but for `"xray-never"` policy.

## `sources/llvm-project/clang/test/CodeGen/xray-typedevent.cpp`
Typed-event counterpart to `xray-customevent.cpp`, checking emission only in effectively instrumented functions and along both branches. The event type integer is local data; the real integration surface is builtin gating.

## `sources/llvm-project/clang/test/CodeGen/zero-call-used-regs.c`
Exhaustive attribute-mapping test for `-fzero-call-used-regs` defaults versus per-function `__attribute__((zero_call_used_regs(...)))` overrides. Important symbols are the ten tiny functions and many check prefixes; integration role is CLI/source precedence for LLVM `"zero-call-used-regs"`, with low semantic complexity but high formatting brittleness.

## `sources/llvm-project/clang/test/CodeGen/zos-pragmas.c`
z/OS pragma smoke test ensuring `#pragma export(a) export(b) export(c)` does not disturb ordinary global emission under hidden visibility. It is more about parser/semantic acceptance than visible IR differences.

## `sources/llvm-project/clang/test/CodeGen/zos-pragmas.cpp`
C++ version of the same z/OS pragma acceptance test. It exercises the pragma when placed before the declarations rather than after.

## `sources/llvm-project/clang/test/CodeGenCUDA/Inputs/cuda-initializers.h`
Shared CUDA test header defining many struct patterns classified as allowed/disallowed for device-side initialization: trivial, empty, undefined, non-empty, virtual, field-initialized, templated, inherited, virtual-base, and embedded-array cases. Integration role is a corpus for CUDA/HIP semantic tests, not codegen itself; study notes should focus on which constructors/destructors are intentionally considered “empty enough.”

## `sources/llvm-project/clang/test/CodeGenCUDA/Inputs/cuda.h`
Minimal CUDA/HIP support shim used by tests, defining host/device/global/shared attributes, `dim3`, kernel launch APIs for HIP/CUDA/LLVM offload, builtin vector structs (`char1`, `float4`, etc.), texture/surface marker types, and device `printf`. Integration role is test scaffolding for parsing and codegen of CUDA constructs; the risk is API drift because this is intentionally a simplified shadow header.

## `sources/llvm-project/clang/test/CodeGenCUDA/cxx-call-kernel.cpp`
HIP/CUDA interop regression ensuring a C++ kernel symbol can be passed to `hipLaunchKernel` and registered correctly when linked as bitcode. Key dependency is the local `cuda.h`; integration role is kernel stub symbol/address formation across separate compilation.

## `sources/llvm-project/clang/test/CodeGenCXX/2003-11-02-WeakLinkage.cpp`
Old regression ensuring inline template instantiations use `linkonce` rather than weak linkage. `thefunc<int>()` is the probe; integration role is template codegen linkage policy.

## `sources/llvm-project/clang/test/CodeGenCXX/2003-11-18-PtrMemConstantInitializer.cpp`
Tiny initializer test for a global array containing a pointer-to-member function constant. `Operator opTab[] = { &Gfx::opMoveSetShowText }` exercises constant emission for member pointers.

## `sources/llvm-project/clang/test/CodeGenCXX/2003-11-27-MultipleInheritanceThunk.cpp`
Compilation-only regression for a multiple-inheritance override taking a by-value `CallSite`, historically sensitive to thunk generation. Integration role is virtual dispatch + MI thunk emission without explicit IR matching.

## `sources/llvm-project/clang/test/CodeGenCXX/2003-11-29-DuplicatedCleanupTest.cpp`
Cleanup CFG stress test with repeated gotos, nested scopes, and destructor calls. The RAII type `F` and functions `atest`, `test`, `test3`, `test4` probe duplicate cleanup elimination and correctness.

## `sources/llvm-project/clang/test/CodeGenCXX/2003-12-08-ArrayOfPtrToMemberFunc.cpp`
Regression for indexing a static array of member-function pointers and invoking through `this`. Integration role is constant member-pointer arrays plus indirect member call lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-01-11-DynamicInitializedConstant.cpp`
Checks that `const int Y = X;` is not emitted as an LLVM constant because it depends on external `X`. The `CHECK-NOT: constant` guards dynamic initialization classification.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-03-08-ReinterpretCastCopy.cpp`
Casts between incompatible pointer-to-member function types across base/derived classes, then invokes through the recast member pointer. Integration role is representation copying and call lowering for PMFs across Itanium/MS ABIs.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-03-09-UnmangledBuiltinMethods.cpp`
Name-mangling regression ensuring a user method named `strlen` is mangled like any ordinary member function. No behavior beyond correct symbol spelling.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-03-15-CleanupsAndGotos.cpp`
Minimal infinite-goto-with-destructor test from an old bug. Integration role is cleanup handling around labels in the presence of a stack object.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-06-08-LateTemplateInstantiation.cpp`
Regression for late template instantiation affecting parameter passing and address-of-function formation (`foo(baz())`, `return (void*)foo`). It exercises template instantiation timing without explicit FileCheck.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-09-27-DidntEmitTemplate.cpp`
Ensures a referenced function template instantiation (`callDefaultCtor<Pass>`) is emitted and not left merely declared. `basic_string::empty()` adds a second ordinary-member-use sanity check.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-11-27-ExceptionCleanupAssertion.cpp`
Crash regression involving temporary construction inside an array initializer with throwing/destructing class `Strongbad`. Integration role is cleanup generation for array-init temporaries.

## `sources/llvm-project/clang/test/CodeGenCXX/2004-11-27-FriendDefaultArgCrash.cpp`
Very small parser/codegen crash test for an inline friend function with default argument defined inside a class. No IR assertions; it simply must compile.

## `sources/llvm-project/clang/test/CodeGenCXX/2005-01-03-StaticInitializers.cpp`
Constant-expression regression checking pointer arithmetic on a null-based member-array address yields the expected integer initializer. `XX` should become constant `4`, so this exercises offsetof-like folding.

## `sources/llvm-project/clang/test/CodeGenCXX/2005-02-11-AnonymousUnion.cpp`
Anonymous-union regression covering same-size and differing-size members, plus volatile global union access. Integration role is union layout, active-member stores, and volatile access codegen.

## `sources/llvm-project/clang/test/CodeGenCXX/2005-02-13-BadDynamicInit.cpp`
Checks that a self-referential aggregate initializer (`shared_null = { shared_null.array }`) does not spuriously create dynamic initialization (`llvm.global_ctors`). Integration role is static initializer self-reference folding.

## `sources/llvm-project/clang/test/CodeGenCXX/2005-02-19-BitfieldStructCrash.cpp`
Crash regression for a class containing a bitfield followed by a non-trivial member (`QChar`). The global `Command X` and `bar()` exercise initialization and field access.

## `sources/llvm-project/clang/test/CodeGenCXX/2005-02-19-UnnamedVirtualThunkArgument.cpp`
Compilation-only test for unnamed parameter handling in virtual thunks with multiple inheritance and overridden `test(bool) const`. Integration role is thunk signature formation.

## `sources/llvm-project/clang/test/CodeGenCXX/2005-02-20-BrokenReferenceTest.cpp`
VLA-based reference regression: binds a reference to a casted variable-length array type and accesses elements. Integration role is preserving runtime VLA layout through references.

## `sources/llvm-project/clang/test/CodeGenCXX/2006-03-01-GimplifyCrash.cpp`
Old crash reproducer for accessing a field through an uninitialized pointer to a polymorphic type. The important part is that Clang codegen tolerates the expression; it is not a correctness test.

## `sources/llvm-project/clang/test/CodeGenCXX/2006-03-06-C++RecurseCrash.cpp`
Recursive type-info hierarchy crash regression involving exceptions, RTTI-related classes, and a custom destructor definition. Integration role is type emission for interdependent polymorphic classes.

## `sources/llvm-project/clang/test/CodeGenCXX/2006-09-12-OpaqueStructCrash.cpp`
Template-instantiation crash test involving nested template members, incomplete types, arrays in destructors, and explicit instantiation `template class D<double>;`. Integration role is recursive type completion during codegen.

## `sources/llvm-project/clang/test/CodeGenCXX/2006-10-30-ClassBitfield.cpp`
Simple bitfield access regression in an inherited class with constructor. `foo(_Rope_RopeRep*)` checks bitfield extraction from a derived object layout.

## `sources/llvm-project/clang/test/CodeGenCXX/2006-11-30-ConstantExprCrash.cpp`
Crash test for taking addresses of a derived global through base pointers in static initialization. `sys_auto_is_null`, `getsys_variables`, and `sys_variables` exercise constant-expression handling with inheritance.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-01-06-PtrMethodInit.cpp`
Complicated constant-initializer regression for `reinterpret_cast` between member-function-pointer types in a static dispatch table, plus templated `GetIID()` statics. Integration role is PMF constant encoding under Apple i386 ABI.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFields-1.cpp`
Packed-layout regression for overlapping `unsigned short` bitfields after an initial full-width field. Integration role is load/store/bit-extract codegen under optional `packed` attribute.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFieldsOverlap-2.cpp`
Another packed-bitfield case using `unsigned long` widths that span/overlap storage units. It stresses correct extraction of `count` from a tightly packed layout.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFieldsOverlap.cpp`
Packed-struct regression where a bitfield cluster is followed by `char c`, forcing nontrivial overlap/alignment decisions. The test function reads `i_Packed`; integration role is precise layout math.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-PackedBitFieldsSmall.cpp`
Edge case where a packed struct is smaller than the nominal bitfield base type (`unsigned long long X:50; unsigned Y:2`). `testM_Packed` and `testM_Packed2` probe extraction of both fields from undersized storage.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-05-StructPackedFieldUnpacked.cpp`
Regression for a packed outer struct containing a naturally aligned inner struct `UnPacked`. Accessing `x.B.Y` checks that packed outer layout does not corrupt inner-field addressing.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-10-PackedUnion.cpp`
Copy-construction regression involving a union nested in a struct/class with `#pragma pack(push, 2)`. Integration role is packed union copy assignment in a user-defined copy constructor.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-04-14-FNoBuiltin.cpp`
Confirms `-fno-builtin` stops builtin folding of `printf` in C++. The only signal is that the IR still contains a normal `printf` call.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-05-03-VectorInit.cpp`
Small vector-initialization regression using a typedef’d `vector_size(16)` type and aggregate literal splat. Integration role is vector constant formation and return passing.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-07-29-RestrictPtrArg.cpp`
Checks that `__restrict` on a pointer parameter becomes `noalias` in IR. It is a direct C++ alias-analysis attribute propagation test.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-07-29-RestrictRefArg.cpp`
Reference-version of the prior test, ensuring `__restrict` on a reference also yields `noalias`. Useful study note: Clang models restricted references similarly to restricted pointers in IR.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-09-10-RecursiveTypeResolution.cpp`
Large recursive-template/type-resolution crash test combining callbacks, iterators, allocators, and container inheritance. Integration role is completing mutually recursive C++ types sufficiently for codegen of `RTRT::unregisterCallback`.

## `sources/llvm-project/clang/test/CodeGenCXX/2007-10-01-StructResize.cpp`
Packed-bitfield store regression under `#pragma pack(4)` where fields exceed ordinary container boundaries. `Foo(Bork*)` exercises widened read-modify-write logic.

## `sources/llvm-project/clang/test/CodeGenCXX/2008-01-12-VecInit.cpp`
Global vector constant initialization smoke test for `v vt = {1,2,3,4};`. Integration role is static initializer emission for vector types.

## `sources/llvm-project/clang/test/CodeGenCXX/2008-05-07-CrazyOffsetOf.cpp`
Constant-folding regression for nonzero-base-address `offsetof`-style math. `offset` should become `8`, confirming pointer arithmetic simplification independent of chosen base value.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-04-23-bool2.cpp`
Crash regression around `bool` bitfields with widths 1 and 7 and aggregate initialization. The runtime `if (int(f.b1) != 1)` is just enough to require proper extraction.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-05-04-PureConstNounwind.cpp`
Attribute propagation test for `const`/`pure` functions in C++ under exceptions, checking both function declarations and call-site attributes (`nounwind`, `willreturn`, `memory(none/read)`). Integration role is semantic-to-IR attribute lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-07-16-Using.cpp`
Tiny name-lookup regression ensuring `using ::A::B;` coexists with an unrelated struct `B`. It simply must compile, covering using-declaration resolution.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-08-05-ZeroInitWidth.cpp`
Zero-width-bitfield initialization smoke test with nested empty-looking layout pieces. Integration role is aggregate zero-initialization in presence of very wide unnamed bitfields.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-08-11-VectorRetTy.cpp`
Template instantiation and vector-return-type regression involving inline MMX-like vector helper `_mm_set1_pi16()` and a global function-pointer array. It is mainly a “don’t crash on vector return in templates” case.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-09-09-packed-layout.cpp`
Compilation-only layout test for packed inheritance with virtual destructor and enum members under i386 Darwin. Integration role is ABI layout sanity for packed polymorphic classes.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-10-27-crash.cpp`
Crash reproducer for a deeply nested aggregate with many unnamed/anonymous bitfields and unions used in a global initializer. Integration role is complex constant aggregate emission.

## `sources/llvm-project/clang/test/CodeGenCXX/2009-12-23-MissingSext.cpp`
Bug regression ensuring a 24-bit signed bitfield is sign-extended before use when passed by value. `bar(struct foo p, int x)` checks repeated `ashr` extraction rather than reading uninitialized upper bits.

## `sources/llvm-project/clang/test/CodeGenCXX/2010-03-09-AnonAggregate.cpp`
Debug-info crash reproducer for multiple anonymous aggregates written on one line, historically exposing MDNode uniquing/RAUW issues. Integration role is DI metadata generation, not runtime semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/2010-05-11-alwaysinlineinstantiation.cpp`
Regression ensuring an `extern template` plus `__always_inline__` constructor does not force constructor emission, while the destructor still appears. Integration role is template instantiation suppression with inline visibility attributes.

## `sources/llvm-project/clang/test/CodeGenCXX/2010-06-22-BitfieldInit.cpp`
Debug-info codegen smoke test for nested structs containing `int :0` bitfields and static initialization. It primarily guards against crashes in metadata/layout handling.

## `sources/llvm-project/clang/test/CodeGenCXX/2010-06-22-ZeroBitfield.cpp`
Another debug-info regression involving a struct containing a zero-width bitfield subobject and a `double` field, then returned by value. Integration role is aggregate layout plus DI stability.

## `sources/llvm-project/clang/test/CodeGenCXX/2011-12-19-init-list-ctor.cpp`
Checks global array initialization when each element contains a non-trivial member `A` constructed from string literals. The test verifies literal constants plus sequential constructor calls into `arr`; integration role is nontrivial global initialization lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/2012-02-06-VecInitialization.cpp`
Simple regression for paren-initializing an ext-vector (`vec_t v(0);`). The checked `store <8 x i8>` confirms scalar-to-vector zero fill lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/2012-03-16-StoreAlign.cpp`
Alignment-sensitive static local initialization test for a `Length` object with `float` storage. It verifies the guardless static `legalWidth` global is aligned and stored with `align 4`, so the integration role is constant-init storage alignment.

## `sources/llvm-project/clang/test/CodeGenCXX/ARM/exception-alignment.cpp`
ARM exception-object alignment regression for throwing a NEON vector type, contrasting EABI vs Android alignment expectations. Integration role is `__cxa_allocate_exception` object alignment for over-aligned thrown values, with target-sensitive store alignment as the main study point.

## `sources/llvm-project/clang/test/CodeGenCXX/DynArrayInit.cpp`
Optimization regression ensuring placement-new zero-initialization of a small char array folds down so `f0()` returns constant zero at `-O3`. Integration role is scalar replacement/constant folding after array value-initialization.

## `sources/llvm-project/clang/test/CodeGenCXX/GH106182.cpp`
C++20 concepts/mangled-name regression for a constrained template-template parameter instantiation. `create_unique<A>()` exists solely to validate mangling of the `requires (S{0}, true)` constraint expression.

## `sources/llvm-project/clang/test/CodeGenCXX/Inputs/cxx20-module-impl-1a.cpp`
Minimal module interface unit defining `export module Foo;`, one exported declaration, and one internal declaration. Integration role is module-codegen scaffolding for downstream tests.

## `sources/llvm-project/clang/test/CodeGenCXX/Inputs/cxx20-module-std-subst-2a.cpp`
Another module input, using a global module fragment and exporting an alias template `str` that substitutes `std::allocator<C>`. It is test data for module name/substitution behavior rather than standalone semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/Inputs/module-extern-C.h`
Header fixture with mixed `extern "C"` and `extern "C++"` declarations. Integration role is source material for linkage/mangling tests.

## `sources/llvm-project/clang/test/CodeGenCXX/Inputs/profile-remap-error.map`
One-line malformed/unsupported profile remapping input: `name unmangled ignored`. It is negative test data for remap parsing.

## `sources/llvm-project/clang/test/CodeGenCXX/Inputs/profile-remap.map`
Valid profile remapping fixture mapping both a name and a type. It supports codegen/profile remap tests elsewhere.

## `sources/llvm-project/clang/test/CodeGenCXX/Inputs/std-compare.h`
Compact libc++-style model of C++20 three-way comparison categories (`partial_ordering`, `weak_ordering`, `strong_ordering`) with conversions and friend comparison operators. Integration role is a local standard-library substitute for codegen/parser tests; study notes should focus on the value encoding (`signed/unsigned char`) and operator `<=>` helpers.

## `sources/llvm-project/clang/test/CodeGenCXX/Inputs/std-coroutine.h`
Minimal coroutine support header defining `remove_reference`, `move`, `coroutine_traits`, `coroutine_handle`, and basic awaitables. Integration role is lightweight scaffolding for coroutine tests, intentionally omitting real library behavior beyond required signatures.

## `sources/llvm-project/clang/test/CodeGenCXX/LoongArch/abi-lp64d-struct-inherit.cpp`
LoongArch LP64D ABI regression ensuring inherited fields are classified like direct fields for register passing/return, except when virtual inheritance forces indirect handling. Key structs are `child1_int32_s` through `grandchild_6_s`; integration role is target C++ record ABI classification, with virtual inheritance and diamond inheritance as the main edge cases.

## `sources/llvm-project/clang/test/CodeGenCXX/OmitRTTIComponentABI/simple-vtable-definition.cpp`
Tests `-fexperimental-omit-vtable-rtti` under `-fno-rtti`, expecting vtables to contain only offset-to-top plus function entry, both for pointer and relative-vtable modes. Integration role is alternate vtable layout generation, with explicit checks that RTTI helper symbols are absent.

## `sources/llvm-project/clang/test/CodeGenCXX/OmitRTTIComponentABI/vbase-offset.cpp`
Virtual-thunk regression for the omit-RTTI vtable ABI, checking that the thunk subtracts two components instead of three when loading vbase offsets. `Base`/`Derived` and their `f(int)` methods are the probes; integration role is thunk arithmetic against changed vtable layout.

## `sources/llvm-project/clang/test/CodeGenCXX/OmitRTTIComponentABI/vtable-layout.cpp`
User-facing `-fdump-vtable-layouts` check for the same omit-RTTI mode, ensuring the dumped layout reports only two entries. Integration role is diagnostics/debug output consistency with codegen layout.

## `sources/llvm-project/clang/test/CodeGenCXX/PR19955.cpp`
Windows DLLimport regression for pointers initialized to imported variables/functions. `varp` and `funp` start null and are assigned in dynamic initializers; integration role is delaying address materialization of imported symbols to init functions rather than static constants.

## `sources/llvm-project/clang/test/CodeGenCXX/PR24289.cpp`
Static-local nested `initializer_list` regression with many elements, checking emitted backing arrays and wrapper objects for multiple list sizes. Integration role is aggregate constant emission for nested `initializer_list`, with easy brittleness from symbol naming conventions.

## `sources/llvm-project/clang/test/CodeGenCXX/PR26569.cpp`
MS ABI vtable emission regression involving `dllimport` template base `B<int>`, `dllexport` derived `C`, and virtual inheritance. Integration role is generating vtables/aliases/RTTI references correctly across import/export boundaries.

## `sources/llvm-project/clang/test/CodeGenCXX/PR28220.cpp`
Regression ensuring explicit instantiation of an imported static data member (`U<int>::u`) does not emit a local initialization function. `S<int> &i = U<int>::u;` is the actual use site.

## `sources/llvm-project/clang/test/CodeGenCXX/PR28523.cpp`
Captured-variable debug helper regression for generic lambdas and `#pragma clang __debug captured`. Integration role is building the captured record and storing the reference to `x` correctly before invoking `parallel_loop`.

## `sources/llvm-project/clang/test/CodeGenCXX/PR37481.cpp`
Compilation-only MSVC regression for pointer-to-member template non-type arguments referencing virtual functions. `h<&Foo::f>()` and `h<&Foo::g>()` ensure codegen tolerates those PMF constants.

## `sources/llvm-project/clang/test/CodeGenCXX/PR42665.cpp`
C++17 CTAD/lifetime regression where a deduced `Pair<Deleter>` contains a polymorphic `Foo`, and a function pointer deleter explicitly destroys `p.first`. Integration role is destructor/lifetime correctness for aggregate CTAD results with virtual destruction.

## `sources/llvm-project/clang/test/CodeGenCXX/PR4827-cast.cpp`
Tiny incomplete-type cast regression: casts `A*` to `B*` where both are forward-declared. It simply verifies codegen handles the reinterpret cast without needing complete definitions.

## `sources/llvm-project/clang/test/CodeGenCXX/PR4983-constructor-conversion.cpp`
Basic constructor-conversion regression: struct `B` initializes member `A` from string literal in its ctor initializer, and `f()` constructs `A` directly. Integration role is overload resolution plus constructor call emission.

## `sources/llvm-project/clang/test/CodeGenCXX/PR5050-constructor-conversion.cpp`
Checks copy-initialization from derived `B` to base `A` uses `A(const A&, int = 1)` with the default argument. Integration role is derived-to-base conversion selecting the copy constructor rather than trivial bitcopy.

## `sources/llvm-project/clang/test/CodeGenCXX/PR5093-static-member-function.cpp`
Simple regression ensuring `a->f()` where `f` is static lowers to a direct call to `a::f()` without loading through the object. Good study note: member-access syntax should not imply instance dispatch for static methods.

## `sources/llvm-project/clang/test/CodeGenCXX/PR5834-constructor-conversion.cpp`
Regression around conversion operator `operator ASTMultiMover()` and constructor overloads when passing a temporary to `f0(ASTMultiPtr)`. Integration role is temporary materialization and conversion sequencing.

## `sources/llvm-project/clang/test/CodeGenCXX/PR5863-unreachable-block.cpp`
Exception CFG crash reproducer requiring nested try/catch, a conditional throw, and an inner empty try/catch. Integration role is forming sane EH blocks even with effectively unreachable paths.

## `sources/llvm-project/clang/test/CodeGenCXX/PR6474.cpp`
Vtable specialization-order regression: partial explicit specializations of virtual members for `X<char>` are declared in different orders across namespaces `test0` and `test1`. Integration role is consistent vtable emission despite specialization definition order.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/available_externally-vtable.cpp`
Relative-vtable ABI regression ensuring `available_externally` vtables do not gain aliases, since they are never emitted from this TU. Integration role is linkage-aware alias suppression for optimization-only vtable definitions.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/child-inheritted-from-parent-in-comdat.cpp`
Cross-COMDAT relative-vtable test where both parent and child vtables/RTTI participate, with `A` inline and `B` key-function-defined here. Integration role is COMDAT ownership plus alias emission under relative vtables; the main study note is how parent/child emission differs based on key function and use.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/child-vtable-in-comdat.cpp`
Variant where only child `B`’s vtable is emitted in COMDAT because creating a `B` instance requires it, while `A`’s is referenced externally without alias creation. Integration role is selective vtable materialization in relative-vtable mode.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/cross-translation-unit-1.cpp`
First half of a cross-TU relative-vtable scenario; this TU defines `A::foo()` and manifests `A`’s vtable. Integration role is ensuring the local vtable layout references both `foo` and externally-defined `bar` correctly through relative offsets.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/cross-translation-unit-2.cpp`
Second half of the cross-TU case; this TU defines `A::bar()` and `B::foo()` and manifests `B`’s vtable. Integration role is cross-TU relative offset formation when base and override methods are defined in different modules.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/cross-tu-header.h`
Shared header declaring polymorphic `A` and derived `B` used by the two cross-TU tests. Integration role is just common ABI surface.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/diamond-inheritance.cpp`
Relative-vtable ABI regression for non-virtual diamond-shaped multiple inheritance. `A`, `B`, `C`, `D` and `D_foo` validate multi-table layout, non-primary thunk entries, and alias creation; study notes should focus on the secondary table for the `C` base with negative offset-to-top.

## `sources/llvm-project/clang/test/CodeGenCXX/RelativeVTablesABI/diamond-virtual-inheritance.cpp`
Most complex relative-vtable test here: virtual diamond inheritance with construction vtables, VTTs, virtual-base offsets, and dynamic dispatch through a virtually inherited base. Integration role is full virtual-inheritance ABI layout under relative vtables, with high risk/brittleness because every offset and VTT slot is explicitly checked.
