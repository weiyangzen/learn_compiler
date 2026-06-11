## `sources/llvm-project/clang/test/CodeGenCXX/clang-abi-compat.cpp`
Lit/FileCheck matrix for `-fclang-abi-compat` across C++98/17/20, testing ABI-version-sensitive manglings for vector arguments, move-only parameter passing, template prefix substitution, NTTPs, expression-primary encodings, inline-variable lambdas, and substitution bugs. Important symbols are `clang39`, `clang5`, `clang12_*`, `expr_primary::*`, `observe_lambdas`, `test10`, and `test_substitution::foo1`; this file sits directly on Itanium mangler/codegen boundaries, so the main risk is silent ABI drift when old-ABI compatibility modes or newer standard rules change.

## `sources/llvm-project/clang/test/CodeGenCXX/clang-call-terminate.uwtable.cpp`
Checks that the helper `__clang_call_terminate` gets the right `uwtable` attribute under `-funwind-tables=0/1/2` while compiling with C++ exceptions enabled. Integration is between exception lowering and LLVM function attributes; the risk is target/runtime unwind metadata changing without updating helper emission.

## `sources/llvm-project/clang/test/CodeGenCXX/clang-sections-1.cpp`
ELF-only test for `#pragma clang section` on `bss`, `data`, and `rodata`, verifying both IR function attributes (`"bss-section"`, `"data-section"`, `"rodata-section"`) and final assembly section directives. Key globals are `a`..`e`; study the distinction between constant init (`a`) and dynamic init (`b`), because section propagation must survive that split.

## `sources/llvm-project/clang/test/CodeGenCXX/clang-sections-tentative.c`
C-mode regression for tentative definitions under `#pragma clang section`, ensuring the first attributed tentative definition keeps its chosen section while later pragmas affect later definitions only where appropriate. Key globals are `x/y/z` and `cx/cy/cz`; the risk is attaching section metadata to the wrong redeclaration or losing it on tentative merging.

## `sources/llvm-project/clang/test/CodeGenCXX/clang-sections.cpp`
Broader pragma-section coverage for ELF and Mach-O: globals, statics, functions, local statics, relro, resets to default, and per-target section names. Important symbols are `a`..`p`, `foo`, `goo`, `hoo`, `fptrs`, and `goo`’s local static `lstat_h`; this file is an integration test for frontend pragma state, IR attributes, and backend section selection, with carry-over/reset bugs the main risk.

## `sources/llvm-project/clang/test/CodeGenCXX/class-layout.cpp`
IR-type layout regression suite for empty classes, vptr placement, inheritance padding, bitfields, `#pragma pack`, and incomplete-type recursion crashes. Namespaces `Test1`..`Test8` encode specific layout cases; the integration point is AST record layout to LLVM type lowering, and the risk is ABI-visible padding/vtable mistakes or crashes during incomplete recursive translation.

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg.cpp`
Windows/MSVC-style `__declspec(code_seg)` plus `#pragma code_seg` precedence test for free functions, member functions, nested classes, virtuals, and compiler-generated copy constructors. Key symbols are `bar_one`, `Foo*`, `FooThree`, `FooFour`, `FooFive`, `FooSix`, and the synthesized copy ctors; the main study note is that this codifies Clang’s intended compatibility with documented and observed MSVC quirks.

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg1.cpp`
Focuses on nested-class `code_seg` inheritance from an outer class versus active `#pragma code_seg`, including deeper nesting (`Inner1::Inner2`). `Foo1`..`Foo5` encode the matrix; the risk is segment propagation logic using outer-class metadata when the active pragma should win, or ignoring an inner-class override.

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg2.cpp`
Template-focused `code_seg` test covering class template members, out-of-line member definitions under changing pragmas, explicit specializations, primary function templates, and explicit specializations that must not inherit the primary’s segment. Key symbols are `ClassOne`, `ClassTwo`, `bar66`, and their callers; integration risk is segment selection at instantiation/specialization time.

## `sources/llvm-project/clang/test/CodeGenCXX/code-seg3.cpp`
Covers overloaded free functions, overloaded virtual members, member-level overrides on top of class-level `code_seg`, and lambda call operators emitted under active pragmas. Important symbols are overloaded `bar_one`, `Base3::barA/barB`, `Foo::bar3/bar4`, and lambdas inside `bar1`/`bar2`; the risk is per-overload or synthesized-closure emission using the wrong segment.

## `sources/llvm-project/clang/test/CodeGenCXX/complex128.cpp`
Very small lowering test for GCC-compatible `__complex128` defined via `mode(TC)`, checking it maps to an alloca of `{ fp128, fp128 }`. Integration is frontend extended-type parsing to LLVM scalar/aggregate representation; the risk is nonstandard mode handling diverging from GCC headers.

## `sources/llvm-project/clang/test/CodeGenCXX/compound-literals.cpp`
Regression file for GCC compound literals in C++: local temporaries, reference binding to compound arrays, global lifetime extension for constant arrays, dynamic global initializers with pointer arithmetic, union compound literals, and lambda-local compound literals. Key symbols are `f`, `g`, globals `p/q/r/PR21912_*`, and `computed_with_lambda`; the main risk is misclassifying lifetime/constant-init versus dynamic-init for these GNU-extension objects.

## `sources/llvm-project/clang/test/CodeGenCXX/condition.cpp`
Validates destruction timing for condition variables and temporaries in `if`, `switch`, `while`, `for`, `do`, and templated control-flow expressions. Important symbols are `X`, `Y`, `ConvertibleToInt`, `getX`, `getConvToInt`, and `instantiated<T>`; this is an EH/cleanup-stack integration test, so the primary risk is missing or duplicated destructor calls when a condition object spans control-flow edges.

## `sources/llvm-project/clang/test/CodeGenCXX/conditional-expr-lvalue.cpp`
Smoke test for lvalue conditional expressions in assignment and member access, including `const` objects and a prvalue-returning branch. `f` and `test0::foo` are the only visible entry points; the study note is that this protects value-category preservation in CodeGen rather than broad semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/conditional-gnu-ext.cpp`
Covers GNU omitted-middle `?:` across pointers, arrays, `_Complex`, lvalue references, class conversions, and temporary materialization. Key namespaces are `radar8446940`, `radar8453812`, `test3`, and `test4`; the main risks are double evaluation, wrong lvalue binding, and missing cleanup when the left operand is used as the selected value.

## `sources/llvm-project/clang/test/CodeGenCXX/conditional-temporaries.cpp`
Optimization-sensitive test for temporary lifetime and destructor balancing in conditionals, including nontrivial, trivial, and empty-dtor types, with checks under Darwin and AMDGPU. Key functions are `lifetime_nontriv`, `lifetime_triv`, `lifetime_nontriv_empty`, and the ctor/dtor counters; the integration role is frontend lifetime marker placement plus LLVM cleanup optimization.

## `sources/llvm-project/clang/test/CodeGenCXX/const-base-cast.cpp`
Checks constant folding of a base-subobject pointer adjustment through `C : A, B` using the experimental constant interpreter. The only observable symbol is global `x`; the risk is incorrect offset computation in constexpr-style pointer arithmetic for multiple inheritance.

## `sources/llvm-project/clang/test/CodeGenCXX/const-dynamic-init.cpp`
Verifies that `const` globals with dynamic initialization stay mutable in IR (`global`, not `constant`) while preserving explicit section attributes. Globals `a`..`e` are the payload; the risk is freezing a dynamically initialized object or dropping its requested section.

## `sources/llvm-project/clang/test/CodeGenCXX/const-global-linkage.cpp`
Tests emission/linkage rules for namespace-scope `const` and `const volatile` scalars and arrays, distinguishing omitted symbols, internal constants, and externally visible constants. Important symbols are `x/y/z` and `z1/z2/z3`; study note: this protects ODR/use-based emission behavior, not runtime execution.

## `sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx11.cpp`
Large C++11/20 constant-initialization suite covering constexpr aggregates/unions, base-class layouts, arrays, member pointers, lifetime-extended temporaries, non-literal constexpr constructors, virtual members, local constexpr vars, label-address folds, and dynamic destructor registration. Key namespaces include `StructUnion`, `BaseClass`, `Array`, `MemberPtr`, `LiteralReference`, `NonLiteralConstexpr`, `VirtualMembers`, `LocalVarInit`, and others; this is a direct integration test for constant evaluation, object layout, vtables, and init/destructor emission, with constant-vs-dynamic boundary mistakes the main risk.

## `sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx1y.cpp`
C++14-focused constant-init regression for constexpr constructors with mutation, modified static temporaries, variable templates of const references, and self-referential/static temporary updates. Key symbols are global `b`, namespace `ModifyStaticTemporary::{a,b,c}`, variable-template refs, `z`, and `z2`; the risk is partial evaluation storing the post-mutation value where the runtime still needs the original temporary state.

## `sources/llvm-project/clang/test/CodeGenCXX/const-init-cxx2a.cpp`
Exercises C++20 constant initialization with constexpr destructors and static/thread-local locals that should not need guards or global init functions. Key objects are `a`, `b`, `c`, `d`, `d_arr`, `d_tl`, and locals in `f`/`g`; the main risk is regressing to dynamic init or emitting atexit/guard scaffolding when constant init is now permitted.

## `sources/llvm-project/clang/test/CodeGenCXX/const-init.cpp`
Baseline constant-init regression across language modes and the new constant interpreter: references to globals/functions, enums, reinterpret casts, label-address differences, compound literals, and bitfield truncation. Important symbols include `a/ar/fr/s`, `PR9558`, `PR11705`, `FoldableAddrLabelDiff`, `PR51105_a/b`, and `x`; the study note is that many cases intentionally must not fold, so the risk is over-eager frontend evaluation.

## `sources/llvm-project/clang/test/CodeGenCXX/consteval-cleanup.cpp`
Ensures a runtime temporary in a `for` condition (`A(1)`) is still destroyed even though a `consteval` object (`P()`) is evaluated during the same comma expression. Key types are `P` and `A`, and function `foo`; the risk is consteval lowering bypassing required runtime cleanup paths.

## `sources/llvm-project/clang/test/CodeGenCXX/constexpr-late-instantiation.cpp`
Simple regression that a constexpr function template defined after use is still instantiated when called from `main`. Key symbol is `foo<T>`; integration is deferred template instantiation, with missed instantiation leading to link errors.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-alias.cpp`
Checks `-mconstructor-aliases` option precedence by verifying whether `B::C1` aliases `B::C2` after conflicting flags on MIPS. The file is about alias generation only; the risk is command-line flag order or alias bookkeeping producing the wrong constructor symbol set.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-attr.cpp`
Verifies `__attribute__((constructor))` / `[[gnu::constructor(P)]]` create correct `@llvm.global_ctors` entries and preserve template-dependent priorities. Important symbols are `Foo::foo`, `template_dependent_cxx`, `template_dependent_gnu`, `f`, and `template_dependent_nttp`; the risk is dropping constructor attributes during template instantiation or mangling.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-conversion.cpp`
Old-style runtime test that converting constructors are used for copy-init, argument passing, and assignment-like syntax. Key class `X`, functions `f`, `g`, and `main` demonstrate `X(int)`, `X(const char*,int)`, and `X()` call paths; the risk is constructor selection or temporary materialization bugs in implicit conversion contexts.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-convert.cpp`
Regression for constructing `Twine` from a string literal through a template member function before passing it by const reference. Key symbols are `Twine`, `error`, and `opt_storage<T>::f`; the main risk is losing the implicit constructor call inside template instantiation.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-default-arg.cpp`
Checks that copy construction with default parameters always lowers to the full `X(const X&, int, int, int)` signature and evaluates `foo()` only when the defaulted `k` is needed. Key symbols are `X`, `foo`, and `main`; risk is default-argument handling on copy-init paths.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-destructor-return-this.cpp`
Target-matrix ABI test for constructors/destructors that return `this`, including Itanium, MS ABI, Fuchsia defaults, thunks, virtual bases, deleting destructors, and the `returned` parameter attribute. Key classes are `A`..`E` and `test_destructor`; this is directly ABI-sensitive, and the main risk is backend-visible signature drift or incorrect call-site annotations for virtual versus direct dtors.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-direct-call.cpp`
MS extension regression for explicit qualified constructor calls on already allocated objects, contrasting direct ctor calls with copy-ctor-like `memcpy` cases on 32/64-bit Windows ABIs. Key classes are `Test1`, `Test2`, `Test3`, and functions `f1`..`f3`; the risk is mishandling this nonstandard syntax or producing the wrong calling convention.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-for-array-members.cpp`
Runtime-oriented smoke test that array members and nested multidimensional array members invoke element constructors and support later traversal. Key types are `S` and `M`; study note: this is mostly guarding constructor-loop emission for aggregate members.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-init-reference.cpp`
Minimal test that a reference member initializer stores the address of the bound global `x` during global construction of `z`. Important symbols are `A::A()` and `z`; the failure mode is straightforward misbinding of a reference member.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-init.cpp`
Broad constructor-initializer regression covering base/member order, arrays of class subobjects, copy-elision-adjacent cleanup, vtable availability during base init (`InitVTable`), zero-init before trivial default construction, synthesized template ctors, and defaulted special members for array fields (`PR10720`). Key symbols are `N`, namespace `InitVTable`, `PR13273`, template `X<T>`, and namespace `PR10720`; the main risk is misordered initialization or bad synthesized special-member code for arrays and polymorphic bases.

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-template.cpp`
Assembly-level regression ensuring template constructors/destructors for nested templates are emitted when needed by `new`/`delete`. Key templates are `B`, `List`, `Node`, and `BinomialNode`; the risk is leaving required specialized ctor/dtor symbols undefined.

## `sources/llvm-project/clang/test/CodeGenCXX/constructors.cpp`
Baseline ctor codegen test for delegating base/complete ctors, inheritance, virtual bases, varargs ctors, abstract-class destructor symbol emission, redeclarations, and forward declarations. Key classes are `A`, `B`, `C`, `D`, plus namespaces `test0`, `test1`, `abstract`, `redecl`, and `fwdecl`; the main study note is that this file mixes correctness and ABI-prescribed symbol emission, especially for abstract dtors that trap.

## `sources/llvm-project/clang/test/CodeGenCXX/control-flow-in-stmt-expr.cpp`
Stress test for GNU statement expressions in C++20 with cleanup-heavy control flow: `return`, `break`, `goto`, array and subobject initialization, lambda init-captures, lifetime extension, `new[]`, and conditional cleanups with active flags. Key helper types are `Printy`, `Printies`, and `HasTrivialABI`; the primary risk is EHStack corruption or incorrect normal-cleanup deactivation across statement-expression exits.

## `sources/llvm-project/clang/test/CodeGenCXX/conversion-function.cpp`
Assembly-focused legacy/XFAIL test for user-defined conversion operators, chained conversions through multiple classes, boolean/int contexts, and inherited conversion visibility. Key types are `S`, `X`, `Z`, `Y`, `O`, `XB`, and `Yb`; the file documents intended call chains, but as an XFAIL it is best read as a regression marker for old behavior rather than a stable contract.

## `sources/llvm-project/clang/test/CodeGenCXX/conversion-operator-base.cpp`
Tiny non-crash test that `switch(B())` can use inherited `A::operator int()`. The integration point is semantic conversion lookup flowing cleanly into CodeGen; the risk is a crash or missed conversion in a base-subobject path.

## `sources/llvm-project/clang/test/CodeGenCXX/convert-to-fptr.cpp`
Tests conversion operators to function pointers and function references, then immediate call through the converted object. Key typedefs are `fp1/fp2/fr1/fr2`, structs `A/B`, and `main`; the risk is conflating function references with pointers or failing to call the conversion operator result.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-1.cpp`
Checks explicit and synthesized copy assignment through bases, unions, and multidimensional arrays, with chained assignment returning a reference. Important symbols are `B`, `M`, `N`, `Q`, `X`, and globals `srcX/dstX/dstY`; the risk is wrong recursive assignment ordering or wrong return type/linkage for synthesized operators.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-2.cpp`
Forces emission of synthesized `A::operator=` by taking its member-function pointer. The file is tiny but ABI-relevant: if CodeGen decides the symbol is unneeded, downstream uses of the member pointer break.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis-3.cpp`
Non-crash regression for synthesized assignment when subobjects themselves have awkward assignment forms (`A& operator=(A&)`, `void B::operator=(B)`). Key type is `C`; study note: the file is about selecting a valid synthesized path, not checking detailed IR.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-synthesis.cpp`
Negative test that a certain synthesized copy-assignment symbol for `X` is not emitted. Types `B`, `M`, `N`, `Q`, and `X` create the context; the risk is over-emitting unnecessary out-of-line operators.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-assign-volatile-synthesis.cpp`
Verifies assignment of a volatile-containing union/bitfield wrapper lowers to `llvm.memcpy` rather than fieldwise stores. Key types are `ioapic_redir_t` and `ioapic_shadow_struct`; the risk is violating volatile or layout expectations by decomposing the assignment.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-elim-2.cpp`
Pre-/post-C++17 copy-elision boundary test for returned temporaries, virtual-base construction from conversion results, a non-elidable member expression, and an elidable call that is not modeled as a copy ctor. Key namespaces are `no_elide_base`, `PR8683`, `PR12139`, and `ElidableCallIsNotCopyCtor`; the risk is guaranteeing elision too early or materializing copies that standards/ABI no longer require.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-elim.cpp`
Negative test that some copy constructor symbols are absent because copy elision occurred, plus an alignment-sensitive copy from an over-aligned global `gv1`. Key symbols are `C`, `S`, `X`, `foo`, and `f`; the main risk is generating a copy ctor call or a misaligned `memcpy`.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-synthesis-2.cpp`
Synthesized copy ctor/assignment for union `PR23373` should use `memcpy`, while a polymorphic `A` copy ctor must reestablish its vptr before copying the rest. Important symbols are `pr23373_a/b`, `pr23373_f/g`, and `A x(A&)`; the risk is union special-member lowering or missing vptr initialization.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-constructor-synthesis.cpp`
Large synthesized-copy-ctor test across bases, members, bitfields, arrays, unions, reference members, default-argument temporaries, and polymorphic/bitfield classes. Key types are `X`, `XM`, namespace `PR6628`, and `rdar13816940::A`; the integration role is recursive special-member synthesis, with order, vptr, and default-arg cleanup bugs the main risks.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-elision.cpp`
Optimization-gap regression showing cases where Clang still materializes copies around conversion constructors in templates. Key templates are `test<A>` and `test<B>`; the `FIXME` comments matter, because the file documents known non-elided behavior rather than a desired optimization endpoint.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-in-cplus-object.cpp`
Checks block capture/copy of a C++ object with a copy constructor that itself has defaulted parameters and a temporary `S`. Key symbols are `TestObject`, `S`, block `V`, and `testRoutine`; the risk is block helper generation missing C++ lifetime semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/copy-initialization.cpp`
Validates copy initialization into a function call from a conversion operator, a temporary `Foo()`, and a named parameter `foo`. Important types are `Foo` and `Bar`; the main integration point is conversion + copy-init lowering into parameter-passing ABI.

## `sources/llvm-project/clang/test/CodeGenCXX/crash.cpp`
Pure “do not crash” regression file for union value-init and a lambda inside a template helper. Key functions are `f` and `PR17476::finalizeDefaultAtomValues`; there is little semantic contract beyond successful parsing/codegen of previously crashing shapes.

## `sources/llvm-project/clang/test/CodeGenCXX/ctor-dtor-alias.cpp`
Extensive constructor/destructor aliasing test across ELF and COFF, including weak ODR comdats, global dtors using base dtors directly, calling-convention mismatches, alias chains, and template dtors. Namespaces `test1`..`test12` plus class `C` cover the cases; the risk is severe linker-visible symbol mismatch if alias/comdat rules or base-dtor substitution change.

## `sources/llvm-project/clang/test/CodeGenCXX/ctor-empty-nounique.cpp`
Regression for `[[no_unique_address]]` empty members on targets where empty returns are not treated as `void`: constructors must not write a dummy byte into nonexistent storage, and non-empty member ctors must receive the correct subobject address. Key types are `S/Z` and `S2/Z2`; the risk is memory corruption around empty subobjects.

## `sources/llvm-project/clang/test/CodeGenCXX/ctor-globalopt.cpp`
Integration test that Clang’s IR for a simple global `B b;` lets LLVM `globalopt` eliminate the static constructor after optimization. Key classes are `A` and `B`; the study note is that the file is less about Clang semantics and more about keeping emitted IR optimizer-friendly.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx-abi-switch.cpp`
Fuchsia-specific ABI override test: with `-fc++-abi=itanium`, ctors/dtors for `B` must use plain `void` signatures instead of Fuchsia’s default “return this” ABI. Key classes are `A` and `B`; the risk is explicit ABI selection not fully overriding target defaults.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx-apple-kext.cpp`
Tests Apple kext mode differences for RTTI/vtables, hosted/freestanding macros, global destructor registration, and synthesized `_GLOBAL__D_*` destructors. Key class `foo`, global `a`, and `is_hosted/is_freestanding` encode the observable effects; the main risk is accidentally emitting hosted runtime dependencies in kext mode.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx-block-objects.cpp`
Checks that block copy/destroy helpers for captured C++ objects call `A`’s copy constructor and destructor. Key symbols are `A`, `main`, `__copy_helper_block_`, and `__destroy_helper_block_`; the risk is incorrect blocks runtime interop with nontrivial C++ object captures.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-defaulted-templates.cpp`
Defaulted constructor emission test for explicit specialization, out-of-line defaulted primary template definition, explicit instantiation, and a global instantiated object. Key symbols are `X<bool>::X()`, `X<T>::X()`, explicit `template X<int>::X()`, and `X<char> x`; the risk is wrong linkage strength for defaulted templated ctors.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-delegating-ctors.cpp`
Delegating-ctor EH regression: delegated subconstruction, destructor cleanup when the delegating body throws, avoiding spurious terminate in non-throwing delegation, zero-init via private delegating ctor, and virtual-base delegation paths. Key symbols are `delegator`, `PR12890::X`, and `PR14588::Foo`; the risk is duplicated or skipped cleanup around delegation boundaries.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-array.cpp`
C++11 array initialization test for arrays of member pointers, value-init encoding of null member pointers, and destructor loops for array temporaries bound to references or passed around. Key namespaces are `ValueInitArrayOfMemPtr` and `array_dtor`; the risks are wrong null-member-pointer encoding and broken cleanup loops for temporary arrays.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-constructors.cpp`
Ensures braced initialization picks the right constructor overload for single objects and arrays, and that tree-transformed template braced-init keeps temporary destruction. Key symbols are `S`, `fn1`..`fn4`, and `TreeTransformBracedInit::foo`; the risk is losing `CXXBindTemporaryExpr` during template transformation.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-references.cpp`
Reference-binding regression for braced-init of scalars, aggregates, arrays, temporaries, abstract-base refs, and subobjects of temporaries. Key pieces are global `extended_string_ref`, namespace `reference`, and `PR23165`; the primary risk is extra temporary materialization or incorrect lifetime extension.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-scalars.cpp`
Very small scalar/value-init file checking zero-initialization of `int i{}` and that `void{}` / `void()` emit nothing beyond the function shell. Key symbol is `GH116440::f`; this protects against unnecessary CodeGen for no-op scalar/value init.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-stdinitializerlist-pr12086.cpp`
Tests nested `std::initializer_list<std::initializer_list<int>>` global initialization for two ABI layouts (`begin+size` and `begin+end`) and for constant versus forced-dynamic initialization. Key symbol is global `nested`; the integration point is initializer_list object layout plus constant-evaluation, with representation mismatches the main risk.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-stdinitializerlist-startend.cpp`
Uses a libc++-style `initializer_list` implemented with `begin/end` pointers to test global and local list construction and destruction ordering around other locals. Important symbols are `globalInitList1`, `fn1`, `fn2`, `fn3`, `destroyme1`, and `destroyme2`; the risk is miscomputing end pointers or destroying backing-array elements at the wrong scope.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx0x-initializer-stdinitializerlist.cpp`
Comprehensive initializer_list lowering test across targets/address spaces, TLS/global lists, nested lists, lifetime/destruction ordering, array `new`, constexpr element materialization, range-for over braced lists, and partially constant globals. Key symbols include `globalInitList1/2`, `thread_local_global_array::x`, `fn1`..`fn11`, `partly_constant::il`, `nested::g`, and several PR namespaces; the biggest risks are address-space mistakes, backing-array lifetime bugs, and incorrect constant/dynamic partitioning.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-exception-spec.cpp`
Checks that dependent `noexcept(sizeof(T)==4)` propagates to IR `nounwind` on definitions, declarations, member templates, pointers-to-functions, and nested template members. Key symbols are templates `f`, `g`, `S::f`, `S::g`, `Nested::f`, and callers `h`, `i`, `j`; the risk is inconsistent instantiation of exception specs between declarations and emitted definitions.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-extern-constexpr.cpp`
Regression for external/static constexpr members across C++11 and C++17, including `available_externally`, `linkonce_odr`, full definitions, POD aggregates, mutable members, and AMDGPU address spaces. Important symbols are `A::Foo`, `CreatePOD::pod`, `Foo::*` members, and internal constexpr globals; the main risk is getting linkage/storage class wrong when a constexpr member becomes ODR-used.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-initializer-aggregate.cpp`
C++11 aggregate-init regression covering reference members, very large mostly-zero arrays, union designated initializers and padding, nontrivial global aggregate construction, and bulk zero-init via `memset`. Key namespaces are `NonAggregateCopyInAggregateInit`, `NearlyZeroInit`, `PR37560`, `NonTrivialInit`, and `ZeroInit`; the risk is either elementwise code explosion or incorrect aggregate/union memory images.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-initializer-array-new.cpp`
Tests `new` of multidimensional arrays with brace initialization, including array cookies for nontrivial element types, explicit initializer prefixes, default-construction of the remainder, and memset-zeroing for trivial types. Key globals are `p`, `q`, `r`, runtime `n`, and types `S` and `T`; the main risk is wrong cookie math or incorrect partial-tail initialization.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-noreturn.cpp`
Minimal attribute test that `[[noreturn]]` on `f()` becomes an IR `noreturn` function attribute. The only dependency is `g()`; the risk is attribute loss on the C++11 spelling path.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-special-members.cpp`
Ensures defaulted move ctor/assignment of `B` use `A`’s copy operations instead of `memcpy`, and that trivial default ctors are not spuriously expected from explicit instantiation contexts. Key symbols are `A`, `B`, `C<0>`, `D`, and `f1/f2/f3`; the risk is treating non-movable subobjects as trivially movable.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-instantiated.cpp`
Template-instantiated TLS variable with non-constant initializer must emit the TLS object, guard, wrapper, and alias pattern correctly, with init code outside the variable’s COMDAT. Key symbols are `TLS<T>::mData`, `current()`, `_ZTH*`, and `_ZTW*`; the risk is COMDAT placement or wrapper emission breaking instantiated TLS semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-reference.cpp`
Checks TLS reference initialization and wrapper emission across ELF/AIX versus Darwin fast TLS calling conventions. Important symbols are `thread_local int &r`, `g()`, `__tls_init`, `_ZTH1r`, and `_ZTW1r`; the main risk is wrapper linkage/calling-convention mismatch or failing to store the referenced address into the TLS slot.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local-visibility.cpp`
Visibility regression for TLS variables and their wrappers, contrasting ELF/AIX hidden/default visibility with Darwin internalized TLS storage and fast wrappers. Key globals are `default_tls` and `hidden_tls`; the risk is linker-visible wrapper visibility drifting from variable visibility.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-thread-local.cpp`
Comprehensive TLS codegen test for globals, statics, class/template members, local statics, guards, wrappers, explicit instantiations, anonymous-namespace TLS, and destructor registration through platform-specific APIs. Key symbols include `a/b/c/d`, `U::m`, templates `V/W/X`, `tls_dtor()`, `__tls_init`, many `_ZTH/_ZTW` wrappers, and platform-specific atexit hooks; this is one of the most ABI-sensitive files in the group, with initialization ordering, wrapper omission, or destructor registration errors the main risks.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-trivial-initializer-struct.cpp`
Simple zero-initialization regression for volatile struct globals and large multidimensional arrays of that struct. Key globals are `testPositions` and `arrayPositions`; the file protects zeroinitializer emission for trivial aggregates.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-unrestricted-union.cpp`
Checks that unrestricted unions with nontrivial members do not implicitly call inactive-member special functions in user-defined union/containing-struct special members. Key types are union `U` and struct `S`; the risk is over-generating ctor/dtor/assign work for inactive union alternatives.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-user-defined-literal.cpp`
User-defined literal codegen coverage for cooked, raw, and template-char-pack literal operators, including use inside `decltype` and template contexts. Important operators are `_x`, `_y`, `_z`, `_f`, `_r`, `_t`, with callers `f`, `g`, `i`, and `h`; the main risk is mangling or call-signature mismatches, especially for template literal operators.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx11-vtable-key-function.cpp`
Verifies vtable emission when the key function is an out-of-line defaulted destructor, a normal virtual method, or when the destructor is deleted and another virtual becomes key. Namespaces `Test1`, `Test2`, and `Test3` are the matrix; the risk is wrong vtable ownership under C++11 defaulted/deleted function rules.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-deduced-return-type.cpp`
C++14 deduced-return-type regression for lambdas returned from functions, global initialization of closure objects, and templates accepting pointers to those closures. Key symbols are `f`, `x`, `g`, `h`, `i`, `j`, and `z`; the risk is incorrect materialization or mangling of deduced closure-return types.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-generic-lambdas.cpp`
Regression ensuring capturing an object with a custom copy ctor into a generic lambda instantiates and emits that copy ctor. Key symbols are `custom_copy_ctor<void>` and `pr22354()`; the risk is generic-lambda capture lowering treating a nontrivial copy as trivial.

## `sources/llvm-project/clang/test/CodeGenCXX/cxx1y-init-captures-eh.cpp`
Exception-handling cleanup test for init-captures, including partially constructed lambdas, capture expressions that throw, `noexcept` temp materialization, and active cleanup flags. Key functions are `f`, `g`, `h`, and types `S` and `T`; the main risk is double destruction or missed lambda/capture cleanup on exceptional exits.
