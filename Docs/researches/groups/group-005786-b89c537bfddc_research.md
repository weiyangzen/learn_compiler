## `sources/llvm-project/clang/test/CodeGenCXX/dllimport.cpp`

- Purpose: exhaustive CodeGen regression suite for Windows-style `dllimport` on globals, functions, variable/function templates, classes, inheritance, static locals, vtables/vbtables, and explicit/implicit template instantiation across MSVC, MinGW/Cygwin, PS4/PS5, 32/64-bit, and optimization modes.
- Important symbols/config: heavy use of `RUN:` matrix and `FileCheck` prefixes (`MSC`, `GNU`, `MO1`, `M18`, `M19`, `PS`, etc.); helper macros (`USE*`) force references so IR is emitted; marker structs distinguish template cases such as implicit instantiation vs explicit decl/spec/def.
- Dependencies/integration: exercises Clang C++ CodeGen decisions around DLL storage classes, linkage (`dllimport`, `dllexport`, `dso_local`, `available_externally`, `linkonce_odr`, `weak_odr`), MS ABI mangling, inline semantics, RTTI/vtable emission, operator new/delete handling, and template attribute propagation.
- Risks/study notes: this file encodes policy details and edge cases more than language semantics; many comments note intentional divergence, warnings, or legacy-MSVC quirks. Good study anchors are: redeclaration conflict handling, when imported inline definitions remain definitions, and when non-imported references suppress `available_externally`.

## `sources/llvm-project/clang/test/CodeGenCXX/dllstorage-visibility.cpp`

- Purpose: verifies that `dllimport`/`dllexport` imply non-hidden linkage intent and interact correctly with ELF-style visibility attributes on Windows targets.
- Important symbols/config: macros `HIDDEN`, `PROTECTED`, `DEFAULT`; `ERR1/ERR2/ERR3` modes check diagnostics forbidding hidden/protected visibility on `dllimport` and hidden visibility on `dllexport`.
- Dependencies/integration: covers attribute merging between storage-class DLL attributes and visibility controls, including inline methods, namespace/class members, and `#pragma GCC visibility`.
- Risks/study notes: the test distinguishes “IR visibility on definitions” from “semantic validity of declarations”; the GNU path still uses Windows DLL storage classes, so it is checking mixed-model behavior rather than pure ELF rules.

## `sources/llvm-project/clang/test/CodeGenCXX/dso-handle-custom.cpp`

- Purpose: checks that a user-provided `__dso_handle` is honored, including hidden visibility, and is used for `__cxa_atexit` registration of a global destructor.
- Important symbols/config: global `A a;`, custom `void *__dso_handle = &__dso_handle;`, optional `HIDDEN` mode, and `use_dso_handle()` to force an ordinary reference.
- Dependencies/integration: targets Itanium C++ ABI destructor registration on Linux, verifying CodeGen for `__cxx_global_var_init` and symbol visibility.
- Risks/study notes: this is ABI plumbing, not front-end semantics; the self-referential initializer is intentional and worth remembering because it proves Clang does not synthesize its own incompatible handle.

## `sources/llvm-project/clang/test/CodeGenCXX/dso-local-executable.cpp`

- Purpose: ensures Clang marks executable-local entities as `dso_local` under static relocation, `-fno-plt`, and MinGW/Cygwin, including vtables, RTTI, constructors, guard vars, and template instantiations.
- Important symbols/config: classes `C`, `HasVTable`, `test2::bar<T>`; checks compare `STATIC`, `NOPLT`, and `MINGW` prefixes.
- Dependencies/integration: exercises linkage and locality decisions for emitted COMDATs, static locals, guard variables, and explicit instantiation declarations in executable builds.
- Risks/study notes: the interesting behavior is target-dependent: some entities are `available_externally dso_local`, some remain plain `available_externally`, and MinGW differs from ELF in spots. Study with an eye on “call locality” vs “linkage kind”.

## `sources/llvm-project/clang/test/CodeGenCXX/dtor-local-lambda-mangle.cpp`

- Purpose: verifies lambda types inside local structs in constructors and destructors get distinct, stable manglings.
- Important symbols/config: `E::E()`, templated `E::E(T)`, and `E::~E()` each create a local struct containing a lambda-initialized member; checks target `_ZTS...` typeinfo names.
- Dependencies/integration: covers Itanium mangling for lambdas in constructor/destructor contexts, including template constructors.
- Risks/study notes: the test is about type naming, not runtime behavior. The destructor case is important because constructor/destructor naming contexts are distinct and historically easy to collide.

## `sources/llvm-project/clang/test/CodeGenCXX/duplicate-mangled-name.cpp`

- Purpose: checks diagnostics for multiple entities defining the same mangled name, while allowing mere declarations with colliding names.
- Important symbols/config: `TEST1` and `TEST3/TEST4` intentionally create clashes between C++ members/globals and `extern "C"` declarations spelled as their mangled names; `TEST2` proves declarations alone are okay.
- Dependencies/integration: exercises Clang’s ODR-ish front-end validation against mangled symbol names before IR emission.
- Risks/study notes: this is symbol-table collision logic, not semantic overloading. Useful distinction: declaration collisions are tolerated; definition collisions are rejected.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-address-space.cpp`

- Purpose: validates `dynamic_cast` lowering on GPU/SPIR-V-style targets where objects, vtables, RTTI, and EH runtime values live in non-default address spaces.
- Important symbols/config: polymorphic `A`/`B`, global `B fail`, function `const B& f(A *a)` with `try`/`catch`; checks both AMDGCN and SPIR-V (`WITH-NONZERO-DEFAULT-AS`).
- Dependencies/integration: covers address-space-qualified RTTI/vtable globals, `addrspacecast`, EH personality/runtime calls, and `__dynamic_cast` signatures.
- Risks/study notes: address-space mismatches are the main hazard; the test documents exact places where Clang must preserve addrspace(1)/addrspace(4) instead of default pointers.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-always-null.cpp`

- Purpose: verifies compile-time elimination of impossible `dynamic_cast`s to null or `__cxa_bad_cast`, while retaining real runtime calls when castability is not statically decidable.
- Important symbols/config: `A`, `B final : A`, unrelated polymorphic `C`; pointer and reference casts in `nonnull1`, `nonnull2`, `f`, `g`, plus `dynamic_cast<void*>` null cases.
- Dependencies/integration: tests front-end exact-type reasoning feeding CodeGen simplification of RTTI calls.
- Risks/study notes: “polymorphic but unrelated” and “final-derived impossible downcast” are distinct cases. Pointer results become `null`; reference results call `__cxa_bad_cast` and end in unreachable code.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-dead.cpp`

- Purpose: ensures an unused `dynamic_cast` result is optimized away at high optimization.
- Important symbols/config: single function `foo(A* a)` assigning `dynamic_cast<B*>(a)` to a dead local.
- Dependencies/integration: checks that CodeGen/optimizer pipeline does not preserve unnecessary `__dynamic_cast` calls when result has no side effects.
- Risks/study notes: extremely narrow regression test; it depends on optimization level (`-O3`) and dead-code behavior, not dynamic-cast semantics broadly.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-exact-disabled.cpp`

- Purpose: verifies when Clang must *not* use exact-vtable fast paths for `dynamic_cast`, even at `-O1`.
- Important symbols/config: two `exact` overloads casting from `A*` to `B final*` and from `C*` to `D final*`; `INEXACT` runs use hidden visibility, Apple kext mode, or `-fno-assume-unique-vtables`.
- Dependencies/integration: tests gating logic for exact dynamic-cast optimization based on vtable uniqueness assumptions and visibility.
- Risks/study notes: the key distinction is not class shape alone; backend assumptions about unique vtables determine whether direct comparisons are legal.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-exact.cpp`

- Purpose: checks the positive side of exact `dynamic_cast` optimization: replacing `__dynamic_cast` with direct vptr/vtable comparisons and offset-to-top arithmetic when safe.
- Important symbols/config: `B final : Offset, A`, large multiple/virtual-inheritance hierarchy `H`, invalid private-base case `H1`, and regression namespaces `GH137518`/`GH64088`.
- Dependencies/integration: covers exact-pointer cast lowering, reference bad-cast paths, multiple-inheritance top adjustment, vtable usage marking, and unreachable/null simplification.
- Risks/study notes: study the contrast between `exact_single`, `exact_multi`, and invalid/private-base cases. The vtable-use regression (`GH64088`) matters because optimized code may still force emission of RTTI/vtable artifacts.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast-hint.cpp`

- Purpose: verifies the numeric hint argument Clang passes to `__dynamic_cast` for different inheritance layouts.
- Important symbols/config: family of classes (`C`..`X`) covering non-public, multiple, and virtual inheritance; checks the fourth `__dynamic_cast` argument on 32/64-bit Darwin.
- Dependencies/integration: exercises ABI-specific dynamic-cast hint computation from class layout metadata.
- Risks/study notes: the hint values (`0`, `-1`, `-2`, positive offsets) are layout-derived ABI details; useful when tracing Itanium RTTI behavior, but not directly user-visible semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic-cast.cpp`

- Purpose: baseline `dynamic_cast` CodeGen test for reference casts with exception handling.
- Important symbols/config: `A`, `B : A`, global `B fail`, function `const B& f(A *a)` wrapping `dynamic_cast<const B&>(*a)` in `try`/`catch (...)`.
- Dependencies/integration: checks use of `__dynamic_cast`, `__cxa_bad_cast`, `landingpad`, and `__gxx_personality_v0`.
- Risks/study notes: small but foundational; other dynamic-cast tests refine or optimize this baseline lowering.

## `sources/llvm-project/clang/test/CodeGenCXX/dynamic_cast-no-rtti.cpp`

- Purpose: proves some `dynamic_cast`s remain legal under `-fno-rtti` when they can be resolved statically without RTTI runtime support.
- Important symbols/config: upcast `B* -> A*` and no-op `B* -> B*`.
- Dependencies/integration: tests the front end’s distinction between syntax requiring RTTI in general and specific casts reducible to simple pointer conversions.
- Risks/study notes: this is intentionally narrow; anything needing runtime class checks would be invalid or require RTTI. The absence of `__dynamic_cast` is the core result.

## `sources/llvm-project/clang/test/CodeGenCXX/eh-aggregate-copy-destroy.cpp`

- Purpose: checks that partially copied aggregate members are destroyed correctly when a later member copy constructor throws.
- Important symbols/config: `ImplicitCopy` has user dtor but implicit copy; `ThrowCopy` throws from copy ctor; `Container` contains `ImplicitCopy b[2]` and `ThrowCopy c`.
- Dependencies/integration: exercises aggregate copy codegen, EH cleanup emission, and the difference between C++98 and C++11 destructor-call placement.
- Risks/study notes: the subtlety is that memcpy-able members still need destruction on unwind if construction of the full aggregate has started.

## `sources/llvm-project/clang/test/CodeGenCXX/eh-aggregated-inits-unwind.cpp`

- Purpose: ensures aggregate-member cleanups during unwind compute member addresses with proper GEPs, not brittle pointer bitcasts.
- Important symbols/config: `Container` with `ImplicitCopy o1` and throwing-copy `ThrowCopy o2`; `Container c2(c1)` triggers copy-init path.
- Dependencies/integration: focuses on IR address calculation for EH destructors in synthesized aggregate copy code.
- Risks/study notes: this is a structural IR correctness test; wrong addressing could silently mis-destroy subobjects on targets with stricter aliasing/layout expectations.

## `sources/llvm-project/clang/test/CodeGenCXX/eh-aggregated-inits.cpp`

- Purpose: checks that memcpy-able aggregate members are initialized once, not redundantly, when combined with a non-trivial copied member.
- Important symbols/config: `Container` with memcpy-able `ImplicitCopy o1` and non-trivial `ExplicitCopy o2`; `CHECK-NOT: @llvm.memcpy` after the intended copy.
- Dependencies/integration: tests aggregate copy construction sequencing and synthesized memcpy usage.
- Risks/study notes: regression is duplicated initialization of trivial-ish members after successful non-trivial initialization; this is about correct staging of synthesized operations.

## `sources/llvm-project/clang/test/CodeGenCXX/eh.cpp`

- Purpose: broad Itanium EH regression suite covering throw construction, rethrow, catch dispatch, function-try-blocks, `__cxa_end_catch` throwing behavior, catch-by-reference adjustments, goto/switch interactions, and conditional throw expressions.
- Important symbols/config: numerous namespaces `test1`..`test17`; checks on `__cxa_allocate_exception`, `__cxa_throw`, `__cxa_rethrow`, `__cxa_begin_catch`, `__cxa_end_catch`, terminate paths, and Darwin alignment differences.
- Dependencies/integration: integrates Clang EH AST lowering with ABI runtime entry points and cleanup generation under C++11 and `-fassume-nothrow-exception-dtor`.
- Risks/study notes: this is a dense map of EH corner cases. Best study slices are: catch object lifetime/order, function-try-block rethrow rules, and when `__cxa_end_catch` must itself be invoked with unwind edges.

## `sources/llvm-project/clang/test/CodeGenCXX/elide-call-reference.cpp`

- Purpose: confirms initialization from a function returning `A&` still invokes the copy constructor and destructor for the local object.
- Important symbols/config: `A& a();` and `A x = a();`.
- Dependencies/integration: covers reference-return initialization semantics in CodeGen, not copy elision from prvalues.
- Risks/study notes: easy to misread as copy-elision coverage; the important point is that binding to a returned lvalue reference still materializes a copy into `x`.

## `sources/llvm-project/clang/test/CodeGenCXX/empty-classes.cpp`

- Purpose: validates layout and codegen around empty bases, empty members, zero-sized arrays, and copy/assignment interactions.
- Important symbols/config: `Empty`, `A/B/C/D`; runtime self-check function `f()` asserts base/member state preservation; namespaces `PR8796`, `rdar20621065`, and `record_layout` cover unions, zero-length arrays, and record-layout crashes.
- Dependencies/integration: exercises empty-base optimization, constructor/copy-assignment lowering, and LLVM type layout generation.
- Risks/study notes: good study case for where empty subobjects must not overwrite adjacent real state. The `rdar20621065::B` type check shows zero-length arrays still affect layout reasoning.

## `sources/llvm-project/clang/test/CodeGenCXX/empty-nontrivially-copyable.cpp`

- Purpose: checks ABI passing rules for empty but non-trivially-copyable class types.
- Important symbols/config: `Empty` with copy ctor and member `check`; `foo(Empty)` must take the object indirectly; `caller` builds a temporary copy before call.
- Dependencies/integration: tests Itanium ABI argument passing/classification for empty non-trivial types on ARM iOS targets.
- Risks/study notes: empty does not mean register/no-storage passing when copy semantics are non-trivial; the hidden temporary is the key ABI behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/empty-struct-init-list.cpp`

- Purpose: verifies aggregate initialization for a struct containing a flexible array of an empty struct type.
- Important symbols/config: empty typedef `a`, struct `c { a b[]; }`, global `c d{}`.
- Dependencies/integration: touches layout and zero-initialization of unusual empty/flexible aggregate forms.
- Risks/study notes: very narrow regression; main concern is that Clang still forms a valid LLVM struct/global despite empty-element flexible storage.

## `sources/llvm-project/clang/test/CodeGenCXX/empty-union.cpp`

- Purpose: smoke test that empty unions, including one with a non-trivial destructor declaration, compile to LLVM IR without crashing.
- Important symbols/config: `union sigval {}`, `union NonPODUnion { ~NonPODUnion(); }`.
- Dependencies/integration: touches record layout and global emission for empty unions.
- Risks/study notes: no `FileCheck`; success is “emit IR at all”. This is mostly a crash/regression guard.

## `sources/llvm-project/clang/test/CodeGenCXX/enable_if.cpp`

- Purpose: checks mangling of `enable_if` constraints and overload selection when taking function addresses.
- Important symbols/config: overloaded `test5`, standalone constrained functions `test1`..`test3`, and virtual member template in `test4<T>`.
- Dependencies/integration: exercises Itanium mangling of constraint expressions and front-end overload ranking.
- Risks/study notes: not a semantic SFINAE test broadly; focus is encoded mangled names and the fact that constrained templates produce distinct symbols.

## `sources/llvm-project/clang/test/CodeGenCXX/enum.cpp`

- Purpose: basic sanity test that a packed enum parameter can be used in emitted code without diagnostics.
- Important symbols/config: `enum A { a } __attribute((packed));` and `int func(A x)`.
- Dependencies/integration: tiny CodeGen path for enum parameter lowering/comparison.
- Risks/study notes: primarily a no-diagnostics regression, not an IR-structure test.

## `sources/llvm-project/clang/test/CodeGenCXX/eval-recursive-constant.cpp`

- Purpose: ensures mutually recursive constant definitions do not crash constant evaluation/IR emission.
- Important symbols/config: `extern const int a,b; const int a=b,b=a; int c()`.
- Dependencies/integration: covers front-end constant initialization handling for recursive references.
- Risks/study notes: there are no checks; the main value is that Clang tolerates the recursive constant setup.

## `sources/llvm-project/clang/test/CodeGenCXX/exception-spec-decay.cpp`

- Purpose: verifies old-style dynamic exception specifications decay array types to pointer types in EH metadata.
- Important symbols/config: `foo() throw(Array)`, `S::foo() throw(S[10])`, templated `S2<T>::foo() throw(T)`.
- Dependencies/integration: checks emitted `landingpad` filter typeinfos (`_ZTIPi`, `_ZTIP1S`) under pre-C++11 exception-spec rules.
- Risks/study notes: legacy feature coverage only; useful when reading historical EH lowering, not modern noexcept-based behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-cxx-ehsc.cpp`

- Purpose: tests Windows `/EHsc`-style behavior around whether calls are emitted as `call` or `invoke` depending on noexcept assumptions and dynamic exception specs.
- Important symbols/config: `test1::never_throws()` as `extern "C"` under `-fexternc-nounwind`, and `test2::throws_int() throw(int)`.
- Dependencies/integration: covers MSVC-style EH lowering decisions for normal calls inside cleanup scopes.
- Risks/study notes: the distinction is call-site unwindability, not catching behavior. Very useful for seeing how Clang models `extern "C"` nounwind assumptions.

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-cxx-new.cpp`

- Purpose: validates MSVC C++ EH IR using funclets for catches and cleanups.
- Important symbols/config: `test_catch()` with typed catches, `Cleanup` dtor that itself calls `f(-1)`, and `test_cleanup()`.
- Dependencies/integration: exercises `catchswitch`, `catchpad`, `catchret`, `cleanuppad`, cleanup unwind-to-caller, and terminate-on-throwing-destructor behavior.
- Risks/study notes: good reference for Windows funclet IR shape. The destructor definition is especially important because it shows terminate handling inside a destructor’s own unwind path.

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-no-rtti.cpp`

- Purpose: confirms EH still emits required RTTI objects under `-fno-rtti` when exception throwing/catching needs them.
- Important symbols/config: classes `A/B/C/D` in `test1`, throws/catches by value/reference/pointer, and expected `_ZTI*` globals.
- Dependencies/integration: separates user RTTI features from ABI-mandated EH typeinfo emission.
- Risks/study notes: `-fno-rtti` is not “no typeinfo anywhere”; EH still needs type descriptors, typically with hidden/linkonce semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh-filter-captures.cpp`

- Purpose: checks how Windows SEH filter/finally helper funclets capture locals, parameters, `this`, statics, and lambda captures.
- Important symbols/config: `test_freefunc`, `S::test_method`, `V::test_virtual`, lambda in `test_lambda`, and `[=]` lambda using `this`.
- Dependencies/integration: exercises `llvm.localescape`, `llvm.eh.recoverfp`, `llvm.localrecover`, and codegen of synthetic filter/finally helpers.
- Risks/study notes: the essential detail is frame-variable recovery, not exception semantics. Valuable when tracing how Clang reconstructs captured state in out-of-line SEH funclets.

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh-filter-uwtable.cpp`

- Purpose: ensures SEH filter funclets receive `uwtable` when unwind tables are requested.
- Important symbols/config: heavily macro-obfuscated setup ending in function `at()` with `__except (aq(*ar, _exception_code(), 0, 0))`.
- Dependencies/integration: targets MS ARM64 SEH funclet attribute propagation under `-funwind-tables=2`.
- Risks/study notes: mostly an attribute propagation regression. The macro noise is incidental; the filter helper definition is the real subject.

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-seh.cpp`

- Purpose: large Windows SEH/C++ EH interaction suite covering personality selection, nested `__try/__except/__finally`, inline/lambda SEH, funclet generation, and semantic restrictions on `__try` in functions requiring C++ unwinding.
- Important symbols/config: `use_cxx`, `use_seh`, `nested_finally`, `use_seh_in_lambda`, inline `use_seh_in_inline_func`, and diagnostic modes `ERR_*`/`NOERR*`.
- Dependencies/integration: tests choice of `__CxxFrameHandler3` vs `__C_specific_handler`, generated filter/finally helpers, `llvm.localaddress`, and front-end rejection of forbidden unwinding contexts.
- Risks/study notes: this file mixes IR-shape tests with semantic diagnostics. The main study axis is “pure SEH funclet lowering” versus “SEH inside a function that also needs C++ object cleanup”.

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions.cpp`

- Purpose: comprehensive Itanium EH/new-expression regression suite covering constructor failure cleanup, placement delete matching, catch object construction, throw in destructors/function-try-blocks, array-new cleanup, and many temporary-lifetime cases.
- Important symbols/config: namespaces `test0`..`test13`; recurring checks for `operator new/delete`, cleanup activation flags, `__clang_call_terminate`, `__cxa_*`, and object destruction order.
- Dependencies/integration: central integration test for C++ EH lowering, object lifetime tracking, temporary cleanups, and allocation/deallocation pairing in CodeGen.
- Risks/study notes: dense but high-value. Best study slices are: new-expression failure cleanup (`test1`-`test4`), nested cleanup flags (`test7`), destructor function-try-block semantics (`test10`), and array-member constructor unwinding (`test11`).

## `sources/llvm-project/clang/test/CodeGenCXX/explicit-instantiation.cpp`

- Purpose: verifies linkage/emission rules for explicit template instantiation declarations/definitions, early vs late instantiation, nested classes, static locals, and defaulted members.
- Important symbols/config: `plus`, namespaces `EarlyInstantiation`, `LateInstantiation`, `PR21718`, `NestedClasses`, `ExportedStaticLocal`, `DefaultedMembers`, and forward explicit instantiations of `S<int>` members before definitions.
- Dependencies/integration: covers `weak_odr`, `linkonce_odr`, `available_externally`, MS vs Itanium differences, and emission of special members triggered by explicit instantiation.
- Risks/study notes: linkage downgrades after an `extern template` are a key subtlety. Good file for learning how Clang separates “instantiated for semantics” from “emitted for codegen”.

## `sources/llvm-project/clang/test/CodeGenCXX/expr.cpp`

- Purpose: miscellaneous expression-codegen smoke tests for short-circuiting, odd compound assignment parsing, `__PRETTY_FUNCTION__`, bit-field lvalues, and conditionals on incomplete types.
- Important symbols/config: `while ( true && xpto[0] )`, `++a += 10`, global `test3g = test3(__PRETTY_FUNCTION__)`, nested assignment to bit-field `(a.j = 2) = 3`, and `cond ? a : b` on incomplete `s5`.
- Dependencies/integration: touches several frontend-to-IR lowering paths but without detailed checks.
- Risks/study notes: mostly crash/acceptance coverage; useful as a grab-bag of edge syntactic forms rather than a deep ABI test.

## `sources/llvm-project/clang/test/CodeGenCXX/ext-int-vector-abi.cpp`

- Purpose: checks ABI lowering and mangling of `_BitInt` vector/ext-vector types relative to equivalent builtin integer vector types across Linux/Windows and 32/64-bit ABIs.
- Important symbols/config: many overloaded `ManglingTestRetParam` functions over `_BitInt`-based vectors and builtin integer vectors; check prefixes `LIN64/LIN32/WIN64/WIN32`.
- Dependencies/integration: exercises calling convention classification, coercion vs byval passing, and both Itanium/MSVC mangling for vectorized extended integers.
- Risks/study notes: the core point is ABI parity with builtin integer vectors of matching shape. Differences across targets are deliberate and instructive, especially small vectors coerced to scalars on some ABIs.

## `sources/llvm-project/clang/test/CodeGenCXX/ext-int.cpp`

- Purpose: broad `_BitInt` CodeGen suite covering struct layout, bitfields, arrays, mangling, RTTI/typeid, varargs, casts, `offsetof`, shifts, vectors, TBAA, zero-init, and large template instantiations.
- Important symbols/config: record layout structs (`BitFields*`, `HasBitInt*`, `S`), `_BitInt`/vector mangling helpers, `TakesVarargs`, `typeid_tests`, `Shift*`, `VectorTest`, `TBAATest`, and namespace `gh189643`.
- Dependencies/integration: spans layout lowering, ABI classification, LLVM scalar/vector integer support, RTTI symbol naming, varargs ABI handling, metadata (`!tbaa`), and template mangling.
- Risks/study notes: one of the richest `_BitInt` references here. Separate concerns carefully: layout/ABI rules, mangling rules, and TBAA rules are independent axes.

## `sources/llvm-project/clang/test/CodeGenCXX/ext-vector-type-conditional.cpp`

- Purpose: verifies ternary `?:` lowering when the condition is an ext-vector type or vector-of-bool, with vector/vector and vector/scalar arms.
- Important symbols/config: typedefs for many ext-vector types; functions `TwoVectorOps`, `TwoScalarOps`, `OneScalarOp`; global operands force loads of different element types.
- Dependencies/integration: tests vector truthiness lowering to elementwise compares/selects, scalar splatting/conversion, and bool-vector bit unpacking.
- Risks/study notes: important distinction between integer vectors used as conditions via elementwise compare-to-zero and true `<N x i1>` bool vectors stored packed in memory.

## `sources/llvm-project/clang/test/CodeGenCXX/extern-c.cpp`

- Purpose: checks namespace-scope `extern "C"` / `extern "C++"` naming, emission, internal aliases for used statics, and a member function defined under `extern "C"` syntax.
- Important symbols/config: globals in namespace `foo`, anonymous-namespace objects exported through `extern "C"`, used static variables/functions inside an `extern "C"` block, and `PR19411::A::f`.
- Dependencies/integration: covers linkage naming, alias generation for internal entities exposed under C linkage spelling, and preservation of C++ mangling where required.
- Risks/study notes: the test demonstrates that `extern "C"` affects linkage names, not object identity or storage duration. The “used static in extern C block” aliasing behavior is easy to overlook.

## `sources/llvm-project/clang/test/CodeGenCXX/extern-section-attribute.cpp`

- Purpose: verifies section attributes on external and defined globals are preserved in emitted IR.
- Important symbols/config: `aa` declared external in `.sdata`, `bb` defined in `.sdata`, and `foo()` referencing both.
- Dependencies/integration: simple attribute-to-IR propagation test.
- Risks/study notes: narrow and stable; mostly useful as a reference for section spelling on globals.

## `sources/llvm-project/clang/test/CodeGenCXX/externc-ifunc-resolver.cpp`

- Purpose: checks `ifunc` declarations inside `extern "C"` blocks use unmangled public names while the resolver remains an internal C++-mangled function aliased as `resolve_foo`.
- Important symbols/config: static resolver `resolve_foo`, four `ifunc` declarations with differing signatures (`foo`, `foo2`, `foo3`, `foo4`).
- Dependencies/integration: covers ELF ifunc emission, aliasing of static C++ functions into C-linkage names, and signature-specific `ifunc` types.
- Risks/study notes: useful ABI/tooling case because the resolver symbol and the ifunc symbol intentionally differ in linkage and naming.

## `sources/llvm-project/clang/test/CodeGenCXX/externc-used-not-replaced.cpp`

- Purpose: ensures a `used` variable declared inside `extern "C"` on Windows is emitted as the real internal symbol, not replaced away by aliasing.
- Important symbols/config: `extern "C" { const char a __attribute__((used)){}; }`.
- Dependencies/integration: checks `@llvm.used` integration with C-linkage globals on COFF/Windows.
- Risks/study notes: extremely targeted regression; the important part is preserving liveness metadata on the actual symbol.

## `sources/llvm-project/clang/test/CodeGenCXX/fake-use-musttail.cpp`

- Purpose: verifies `llvm.fake.use` for extended variable liveness is emitted immediately before a `musttail` call and before alternate returns.
- Important symbols/config: `foo(int *e)` tail-calls `bar(e)` with `[[clang::musttail]]`.
- Dependencies/integration: tests interaction between debug/liveness preservation instrumentation and strict `musttail` IR placement rules.
- Risks/study notes: order matters here; inserting fake uses too early or after the tail call would violate either liveness intent or IR verifier constraints.

## `sources/llvm-project/clang/test/CodeGenCXX/fastcall.cpp`

- Purpose: checks x86 `fastcall` lowering for references and class-by-value parameters.
- Important symbols/config: `foo1(int&)`, `foo2(S1,int)`, and callers `bar1`, `bar2`.
- Dependencies/integration: covers `x86_fastcallcc` plus `inreg` placement for reference/object/int parameters on 32-bit x86.
- Risks/study notes: small ABI regression test; useful when tracing how non-trivial by-value objects are still passed as pointers under calling convention rules.

## `sources/llvm-project/clang/test/CodeGenCXX/fcheck-new.cpp`

- Purpose: validates `-fcheck-new` inserts a null check before running a constructor for class allocations, but not for scalar `new int`.
- Important symbols/config: `A *test0()` and `int *test1()`.
- Dependencies/integration: covers front-end instrumentation of `new` expressions under `-fcheck-new`.
- Risks/study notes: the distinction is class construction side effects. Returning raw storage for `new int` needs no constructor guard.

## `sources/llvm-project/clang/test/CodeGenCXX/finegrain-bitfield-access.cpp`

- Purpose: checks `-ffine-grained-bitfield-accesses` narrows loads/stores to natural subfield widths when possible, and that ASan disables this split behavior.
- Important symbols/config: structs `S1`, `S2`, `S3`; accessor/mutator functions for 8-, 16-, and 32-bit bitfields; `SANITIZE` prefix shows fallback wide accesses.
- Dependencies/integration: exercises layout-aware bitfield load/store selection and sanitizer interaction.
- Risks/study notes: important tradeoff: fine-grained access is better for codegen, but sanitizers require wider accesses to preserve instrumentation semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/finegrain-bitfield-type.cpp`

- Purpose: verifies struct LLVM types under `-ffine-grained-bitfield-accesses` are split into smaller storage units instead of monolithic packed integers.
- Important symbols/config: `S4` and `S5`, with expected LLVM types using `i32`/`i16` pieces rather than `i48`/`i80`.
- Dependencies/integration: targets record-layout/type-lowering, not field read/write code.
- Risks/study notes: architecture choice matters: X86-64 and RISC-V are both checked to show this is type-layout policy, not just native-small-int availability.

## `sources/llvm-project/clang/test/CodeGenCXX/fixed-point-mangle.cpp`

- Purpose: checks Itanium mangling for fixed-point `_Accum` and `_Fract` types, including signed/unsigned and `_Sat` variants.
- Important symbols/config: overload families `func` and `func2` covering primary and aliased spellings.
- Dependencies/integration: purely mangling/symbol-generation coverage for fixed-point extensions.
- Risks/study notes: no behavioral codegen here; this is a naming-ABI test. Aliased spellings are expected to mangle identically to canonical type forms.

## `sources/llvm-project/clang/test/CodeGenCXX/flatten.cpp`

- Purpose: verifies `[[gnu::flatten]]` on a function causes inlining of a trivial callee at IR emission time.
- Important symbols/config: `f()` and flattened `g()`.
- Dependencies/integration: tests attribute-driven inlining decisions visible in generated IR.
- Risks/study notes: minimal test; absence of a call is the point.

## `sources/llvm-project/clang/test/CodeGenCXX/flexible-array-init.cpp`

- Purpose: checks global flexible-array-member initialization for constant expressions, zero-initializer sizing, and known unsupported non-constant forms.
- Important symbols/config: `A { int x; int y[]; }`, globals `a`, `b`; failure modes `FAIL1`..`FAIL4`; namespace `zero_initializer`.
- Dependencies/integration: covers flexible array lowering into concrete LLVM aggregate sizes for globals.
- Risks/study notes: Clang only handles compile-time-constant forms here; dynamic expressions in flexible initializers are explicitly rejected.

## `sources/llvm-project/clang/test/CodeGenCXX/float128-declarations.cpp`

- Purpose: broad declaration/use test for `__float128` across namespaces, files, classes, templates, locals, and different target mangling schemes.
- Important symbols/config: namespace-scope/internal globals, class `C1`, template `func1t`, specialization `S1<__float128>`, and local arithmetic in `main`.
- Dependencies/integration: covers type lowering to `fp128`, target-specific mangling (`u9__ieee128` vs x86-specific), constant emission, template instantiation, and constructor/member function signatures.
- Risks/study notes: this is mostly “can appear everywhere” coverage plus mangling. The two check families reflect true ABI naming differences, not incidental formatting.

## `sources/llvm-project/clang/test/CodeGenCXX/float16-declarations.cpp`

- Purpose: analogous declaration/use coverage for `_Float16` on AArch64, including globals, arrays, class members, templates, locals, and conversions.
- Important symbols/config: namespace/file globals, `C1`, template `func1t`, specialization `S1<_Float16>`, and conversion cases to `float`, `double`, and `long double`.
- Dependencies/integration: tests `_Float16` lowering as `half`, mangling as `DF16_`, constant rounding, memcpy of aggregates containing half, and FP extension conversions.
- Risks/study notes: conversion rounding is visible in checks; the test is also a reminder that `_Float16` constants often round at parse/semantic time.

## `sources/llvm-project/clang/test/CodeGenCXX/fmv-namespace.cpp`

- Purpose: verifies AArch64 function multiversioning works correctly for namespace members and namespace-reopened definitions, with resolver generation.
- Important symbols/config: `Name::foo` with `default` and `sve`, `OtherName::foo` only `sve`, and `Foo::bar` with `default` and `mops`.
- Dependencies/integration: exercises FMV ifunc emission, resolver generation, target-feature bit tests, and namespace-scoped symbol naming.
- Risks/study notes: useful for understanding that the canonical symbol becomes an ifunc only when multiple versions exist; a single-version function remains ordinary.

## `sources/llvm-project/clang/test/CodeGenCXX/fno-unroll-loops-metadata.cpp`

- Purpose: checks `-fno-unroll-loops` attaches `llvm.loop.unroll.disable` metadata to generated loops at optimization levels above `O0`.
- Important symbols/config: `while_test`, `do_test`, `for_test`; metadata nodes `[[LOOP_*]]`, `llvm.loop.mustprogress`, `llvm.loop.unroll.disable`.
- Dependencies/integration: tests loop metadata generation in Clang IR emission, before optimization passes.
- Risks/study notes: O0 deliberately does not attach the metadata here; this is a frontend policy choice, not optimizer behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/for-cond-var.cpp`

- Purpose: validates cleanup generation for C++17-style condition variables in `for` loops, especially under `continue` and `break`.
- Important symbols/config: class `A` with ctor/dtor and bool conversion; `PR49585`, `PR49585_break`, and `incless_for_loop`.
- Dependencies/integration: exercises lifetime of condition-scope temporaries, cleanup dispatch state, and CFG shape for condition declarations in loops.
- Risks/study notes: the tricky part is that the condition variable must be destroyed on every exit path from each iteration, including `continue` backedges and `break` exits.

## `sources/llvm-project/clang/test/CodeGenCXX/for-loop-init-ternary-operator-statement.cpp`

- Purpose: checks IR for a `for` loop whose condition is a declaration initialized by a ternary operator.
- Important symbols/config: `for (int i = 0; int x = i < 2 ? 1 : 0; i++)`.
- Dependencies/integration: tests condition-declaration lowering, ternary-to-select emission, and ordinary loop control flow/metadata.
- Risks/study notes: simple but useful as a CFG example: the ternary result is stored into the condition variable, then tested separately.
