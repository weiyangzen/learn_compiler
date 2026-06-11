## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-vtables-virtual-inheritance.cpp`
Purpose: large MS ABI regression suite for virtual inheritance vftables, thunks, return adjustments, destructor slots, and mangled symbol names under `-fms-extensions -fno-rtti -fdump-vtable-layouts`. Important symbols are the inheritance lattices around `A/B/C/D`, the `vdtors` and `return_adjustment` namespaces, and many `MANGLING-DAG`/`CHECK-LABEL` assertions that pin exact vfptr placement, vbtable indices, thunk `this` adjustments, and special deleting-destructor entries. Dependencies/integration: tied to Win32/i386 Microsoft ABI lowering and LLVM IR emission; it acts as broad regression coverage for prior PRs noted inline. Risks/study notes: extremely brittle to intentional ABI/mangling changes; study by grouping cases into plain override, diamond/vbase reorder, deleting-dtor, and covariant-return-adjustment scenarios.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-compatibility.cpp`
Purpose: checks two MS-compatibility behaviors: static const template member emission and pseudo-destructor handling on `void*`. Key symbols are `S<char>::x`, `destroy(T*)`, and `f()` calling `destroy((void*)&a)`, with FileCheck asserting mangled names and that the pseudo-dtor path emits no calls. Dependencies/integration: MS compatibility mode on Win32 codegen. Risks/study notes: catches accidental emission of destructor calls for `void` pseudo-dtors and symbol/linkage mismatches for specialized static data.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-inaccessible-base.cpp`
Purpose: verifies pointer conversion chooses the direct `A` base path in multiple-inheritance layouts under MS compatibility. Key cases are `C : A, B` and `D : B, A`, where `a_from_c` should be identity and `a_from_d` should add 8 bytes on x64. Dependencies/integration: depends on Windows/MSVC object layout and implicit base-cast codegen. Risks/study notes: useful for studying base-path selection independent of access control; offset expectations are layout-sensitive.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-interface.cpp`
Purpose: tests `__interface` lowering on the GNU Windows triple with MS extensions enabled. Important symbols are interface `I`, override in `S`, constructor chaining `SC1/SC2`, and vtable stores for `I` and `S`. Dependencies/integration: mixes MS surface syntax with Itanium-style mangling/MinGW target conventions, so it validates frontend parsing plus codegen lowering. Risks/study notes: good minimal case for how `__interface` still produces normal methods/vtables rather than a special ABI form here.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-new.cpp`
Purpose: checks MSVC-compatible overload resolution for placement `new`/`new[]`, especially fallback from array form to scalar form. Key symbols are global `operator new(size_t, arbitrary_t)`, global `operator new[](size_t, arbitrary2_t)`, and namespace `PR13164` classes `S` and `T`. Dependencies/integration: tests only codegen-visible operator selection by mangled callee name. Risks/study notes: main hazard is silently picking the wrong allocation function for array syntax when class/global candidates differ.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-no-rtti-data.cpp`
Purpose: verifies `-fno-rtti-data` suppresses RTTI pointers in vftables while leaving runtime RTTI uses working. Key symbols are `S/U`, `typeid(*getS())`, and `dynamic_cast<U&>(*getS())`, with checks for vftable shape and `__RTDynamicCast` arguments. Dependencies/integration: MS RTTI runtime calls remain referenced even when vtable RTTI slots are removed. Risks/study notes: distinguishes “no RTTI data in objects” from “no RTTI operations at all”.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-templ-uuidof.cpp`
Purpose: exercises `__uuidof` on template instantiations and specializations carrying `__declspec(uuid(...))`. Important symbols are `X<T>`, `Y<T>`, and globals `xa/xb/xc/xd/yd`, which assert that GUID globals resolve from the right decorated type. Dependencies/integration: MS extensions plus GUID constant emission on Win32. Risks/study notes: study specialization precedence here: `X<C>` changes once its explicit specialized UUID appears.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-uuidof-mangling.cpp`
Purpose: verifies mangling of `__uuidof` in template non-type args and `decltype` expressions, including ABI compatibility differences between Clang 11 and 12 spellings. Key symbols are `UUIDTest`, `UUIDTestTwo`, `test_uuidofType`, `test_uuidofExpr`, and `test_uuidofExpr2`, with versioned `CHECK-V11/V12` expectations. Dependencies/integration: targets mangling only, not semantic GUID value creation. Risks/study notes: very sensitive to ABI compatibility flags; good reference for how `__uuidof` expression forms get encoded in mangled names.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-uuidof.cpp`
Purpose: broad `__uuidof` codegen test for GUID constant emission, references/pointers to GUIDs, `_uuidof(0)`, static initialization, and alternate `_GUID` definitions. Important configuration is `DEFINE_GUID`, `BRACKET_ATTRIB`, `WRONG_GUID`, plus globals like `thing`, `g`, `const_init`, `gr`, `gp`, `cp`, `zeroiid`. Dependencies/integration: covers both value materialization into `_GUID` objects and canonical linkonce GUID globals on Linux triples with MS extensions. Risks/study notes: distinguishes constant-init from memcpy-based runtime init; wrong `_GUID` shape intentionally degrades to zeroinit/runtime copy behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors-new-array.cpp`
Purpose: checks that array allocation triggers emission of vector deleting destructors even when the normal destructor is declared elsewhere or defaulted out-of-line. Key symbols are classes like `ForwardDeclared`, `DefinedInTU`, `DeclDerived`, `InlineDefaulted`, `OutOfLineDefaulted`, `Container<int>`, and `TemplateAllocated`, with `CHECK-NOT` cases for non-allocated/non-virtual cases. Dependencies/integration: x64 MSVC ABI, `new[]` codegen, dllexport/dllimport, explicit template instantiation. Risks/study notes: important distinction is “needs vector deleting dtor because array new appears in TU” vs ordinary virtual destructor presence.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors.cpp`
Purpose: full behavioral test for MS vector deleting destructor ABI, delete[] lowering, alias-vs-definition choices, array cookies, class-specific delete, and ABI-compat mode changes (`??_E` vs older `??_G`). Important symbols include `Bird/Parrot`, `JustAWeirdBird`, `HasOperatorDelete`, `Derived`, and template `S<AllocatedAsArray[1][3]>`. Dependencies/integration: heavily tied to x86/x64 Windows codegen and runtime delete entry points `??_V`/`??3`; also checks `-fclang-abi-compat=21`. Risks/study notes: dense but canonical reference for the implicit flag parameter bits, cookie math, and when devirtualization is not permitted.

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors2.cpp`
Purpose: regression test that vector deleting destructors are still emitted without unresolved references and trap when no valid vector delete exists. Key symbols are `DrawingBuffer`, `NoExport`, `RefCounted<T>`, and `Test` with deleted sized delete[] overloads. Dependencies/integration: MS ABI plus dllexport/dllimport and sized delete selection; checks both x86 and x64. Risks/study notes: useful for failure-mode study: scalar delete path remains valid while vector-delete-after-array-destroy can intentionally lower to `llvm.trap`.

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-new-abi.cpp`
Purpose: verifies MinGW/Cygwin calling-convention difference for member function declarations. Key symbol is `test1::foo::f`, where MinGW uses `x86_thiscallcc` and Cygwin does not. Dependencies/integration: target triple-specific ABI switch, not semantics. Risks/study notes: tiny but valuable for catching backend CC regressions across GNU Windows targets.

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-template-dllexport.cpp`
Purpose: tests dllexport/dllimport behavior for explicit template instantiations, extern templates, and nested class members on MinGW/Cygwin targets. Important symbols are `c<T>`, `outer<T>::f`, `outer<T>::inner::f`, and the `USEMEMFUNC` helper forcing references. Dependencies/integration: Windows visibility attributes applied to templated entities. Risks/study notes: especially checks that dllexport on an outer class template does not automatically export nested `inner::f`.

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-thread-local.cpp`
Purpose: confirms MinGW emits an extern-weak TLS init thunk declaration for an external `thread_local` variable. Key symbol is `var` and the expected `_ZTH3var` declaration used by `get()`. Dependencies/integration: GNU Windows TLS model. Risks/study notes: minimal linkage test; breakage here usually means wrong TLS access protocol rather than wrong expression semantics.

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-w64-exceptions.c`
Purpose: driver-level test of default and overridden exception models for Windows GNU targets. Important configuration is the matrix of `-fsjlj-exceptions`, `-fseh-exceptions`, and `-fdwarf-exceptions`, with FileCheck reading emitted `-exception-model=` flags. Dependencies/integration: clang driver option precedence, not IR generation. Risks/study notes: inline command ordering matters; the last conflicting flag wins in some cases.

## `sources/llvm-project/clang/test/CodeGenCXX/mingw-w64-seh-exceptions.cpp`
Purpose: checks that emitted EH personality matches target/exception model and that cleanup code uses `invoke`/`landingpad`. Key symbols are `Cleanup`, `foo`, `bar`, and `test()`. Dependencies/integration: x64 GNU Windows with SEH should use `__gxx_personality_seh0`; i686 GNU Windows uses DWARF personality `__gxx_personality_v0`. Risks/study notes: this is the codegen counterpart to the driver test above.

## `sources/llvm-project/clang/test/CodeGenCXX/mips-size_t-ptrdiff_t.cpp`
Purpose: verifies ABI-correct underlying types for `size_t` and `ptrdiff_t` by observing mangled names and selected `operator new/new[]` overloads. Key cases are O32, N32, and N64 checks around `_Znwj` vs `_Znwm` and mangled parameter types for `size_t_arg`/`ptrdiff_t_arg`. Dependencies/integration: target ABI affects both overload resolution and symbol mangling. Risks/study notes: this is about exact typedef identity, not just width.

## `sources/llvm-project/clang/test/CodeGenCXX/module-extern-C.cpp`
Purpose: ensures `extern "C"` functions defined in a C++20 module interface still emit unmangled C symbols. Key symbols are `foo`, `bar`, `baz`, and `double_func`, plus the global module fragment include. Dependencies/integration: C++20 module parsing combined with C linkage handling. Risks/study notes: small but important check that module ownership does not leak into linkage naming.

## `sources/llvm-project/clang/test/CodeGenCXX/module-initializer-guard-elision.cpp`
Purpose: split-file test for when module initializer guard variables can be omitted or must be kept. Important pieces are modules `O/P/Q/R/S/T/U`, their imports, and checks on `_ZGIW*` plus presence/absence of `__in_chrg` guard stores. Dependencies/integration: C++20 module init synthesis across interface, global module fragment, and private fragment imports. Risks/study notes: good study ladder from no-init/no-import to transitive-init-required cases.

## `sources/llvm-project/clang/test/CodeGenCXX/module-intializer-pmf.cpp`
Purpose: verifies one module initializer covers globals from global module fragment, exported interface, and private module fragment. Key symbols are globals `G`, `IM`, `P` and the synthesized `_ZGIW6HasPMF`. Dependencies/integration: module initializer aggregation, not PMF semantics despite filename typo/legacy naming. Risks/study notes: three separate `__cxx_global_var_init` calls are intentionally funneled through one module-init function.

## `sources/llvm-project/clang/test/CodeGenCXX/module-intializer.cpp`
Purpose: end-to-end split-file module initializer test across interface units, partition, importer TU, and implementation unit. Important symbols are modules `N`, `O`, `M:Part`, `M`, import users `useM.cpp` and `M-impl.cpp`, plus `_ZGIW*` declarations/calls. Dependencies/integration: C++20 module import graph and dynamic initialization sequencing. Risks/study notes: demonstrates that importing a module in a normal TU or implementation unit triggers a global ctor that calls the module initializer.

## `sources/llvm-project/clang/test/CodeGenCXX/move-assignment.cpp`
Purpose: checks synthesized move assignment for aggregate-like `B` calls `A::operator=(A&&)` for the class member and bulk-copies the trailing trivial fields. Key symbols are `A`, `B`, and `test1()`. Dependencies/integration: C++11 special member generation and LLVM memcpy emission. Risks/study notes: test specifically guards against scalar stores replacing the expected memcpy chunk.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-constexpr-static-data-member.cpp`
Purpose: verifies MSVC codegen emits constexpr static data members of array, pointer, and user-defined type forms as linkonce ODR constants. Key symbols are `S::sdm_char_array`, `S::sdm_char_ptr`, and `S::sdm_udt`. Dependencies/integration: Windows mangling and constant emission rules for inline constexpr members. Risks/study notes: good compact reference for how these distinct constexpr categories lower.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-inheriting-ctor.cpp`
Purpose: checks linkage/comdat policy difference between synthesized inheriting constructors and ordinary template constructors on MSVC ABI. Key symbols are `B<bool>`’s inheriting ctor and `c<e,b>`’s non-inheriting ctor. Dependencies/integration: Windows constructor mangling, exception-enabled codegen, and COMDAT emission. Risks/study notes: regression focus is subtle linkage, not runtime behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-inline-asm-fields.cpp`
Purpose: tests MS-style inline asm field/member addressing, including nested fields, namespace globals, templates, and named asm functions. Important symbols are `A`, `asdf::a_global`, `msvc_dcas_x86<Signed>::store`, and the `"PR26001"` asm label. Dependencies/integration: x86-only asm-block parsing and IR constraint generation. Risks/study notes: study the generated GEP chains before the asm call; that is the actual semantic content being pinned.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-inline-asm-return.cpp`
Purpose: verifies MS inline asm return-value conventions on i686 Windows, including use of `EAX`, `EDX:EAX`, truncation for smaller scalars, bool materialization, and aggregate return via registers. Key symbols are the `f_i64`, `f_i32`, `f_i16`, `f_i8`, `f_i1`, `f_s4`, and `f_s8` functions. Dependencies/integration: x86 asm-block lowering and ABI return conventions. Risks/study notes: very register-order sensitive; reverse-order variants ensure Clang tracks final architectural return state, not statement order artifacts.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-integer-static-data-members-exported.cpp`
Purpose: ensures integer-like in-class static member definitions inside a `dllexport` class are emitted even if unreferenced. Key symbols are `S::x`, `S::y`, and nested `NonExported::z`, with the latter intentionally absent. Dependencies/integration: MS extensions, export semantics, and ODR constant emission. Risks/study notes: nested class non-inheritance of `dllexport` is the main edge case.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-integer-static-data-members.cpp`
Purpose: covers emission rules for static const integral members across inline initializers, out-of-line definitions, and reference/no-reference cases. Key symbols are the seven `S::...` members and `foo1`–`foo4` forcing odr-use. Dependencies/integration: common Win32/MSVC name mangling but the logic is about C++ ODR and definition selection. Risks/study notes: useful matrix for when Clang emits `external`, `linkonce_odr`, or strong constants.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-local-vft-alias-comdat.cpp`
Purpose: regression test for local-template vftable alias emission and avoiding incorrect COMDAT on an internal alias. Important symbols are template `T<a>`, lambda instantiation inside `s` construction, and the alias `??_7?$T@V<lambda_0>@@@@6B@`. Dependencies/integration: MSVC vftable symbol emission for local/anonymous types. Risks/study notes: mostly a linker-behavior test; wrong COMDAT here can produce duplicate/invalid local vftable handling.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-lookup-template-base-classes.cpp`
Purpose: smoke test that dependent-base member lookup in MS compatibility mode does not crash codegen. Key symbols are `Base::b`, `Derived<Base>::d`, and `use()`. Dependencies/integration: frontend name lookup with dependent base classes under MS rules. Risks/study notes: no FileCheck because success is “compiles without crashing”.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-mangle-requires.cpp`
Purpose: verifies MS mangling remains stable for constrained templates and requires-expressions, including lambdas inside constraints. Important symbols are `Regression1::operator<=>`, `foo()`, `Regression2::__to_address`, and `GH147650::f<42>()`. Dependencies/integration: C++20 concepts parsing plus MS ABI mangler. Risks/study notes: this is primarily about mangling survivability as requires-expression AST shapes evolve.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-novtable.cpp`
Purpose: checks `__declspec(novtable)` suppresses vftable emission for marked classes while normal classes still emit them. Key symbols are `A1/A2/B1/B2/C` and their expected present/absent `??_7...` globals. Dependencies/integration: MS extensions and virtual inheritance layouts. Risks/study notes: useful distinction between novtable on a base vs a derived class; suppression is selective, not contagious to unrelated types.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-property-new.cpp`
Purpose: tests interaction of `__declspec(property)` getter expressions with placement `new` arguments, including array-indexed properties and template properties. Key symbols are `S::x`, `S::y[]`, `TS<double>::t`, `TS<double>::r[]`, and `S::operator new(size_t,int)`. Dependencies/integration: MS property syntax lowering plus overload call formation. Risks/study notes: all checks are about evaluating property getters first and passing converted results into `operator new`.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-property.cpp`
Purpose: broad codegen test for MS property get/put lowering across scalar, multidimensional, templated, compound-assignment-like, and chained access patterns. Important symbols are `Test1::X`, `S::x/y/z`, template `St<T>::x/y`, and function template `foo`. Dependencies/integration: MS property syntax with normal method calls and conversions. Risks/study notes: rich study sample for how property syntax expands; especially useful for read-modify-write and overloaded getter/putter signatures.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thread_local.cpp`
Purpose: verifies MSVC-style thread-local initialization, guards, linker options, and compatibility-version differences. Key symbols are templated `thread_local A a<T>`, `b`, references `c/d`, `e`, helper `__tls_init`, and `__dyn_tls_on_demand_init`; flags `-fno-ms-tls-guards` and `-ftls-model=local-dynamic` alter expectations. Dependencies/integration: Win32 TLS runtime protocol and compatibility version gating. Risks/study notes: the guard variable and on-demand init call are the key moving parts.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-ehspec.cpp`
Purpose: ensures MS thunks using `musttail` with `inalloca` parameters do not introduce EH terminate-scope scaffolding. Key symbols are `NonTrivial`, `A::f`, `B::f`, and thunk `?f@C@@G3AEXUNonTrivial@@@Z`. Dependencies/integration: i686 MSVC ABI, exceptions enabled, `inalloca` calling convention. Risks/study notes: regression is structural IR corruption: a thunk must remain a direct `musttail` forwarder without `invoke`.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-unprototyped-return.cpp`
Purpose: negative test that Clang diagnoses unsupported return-adjusting thunk generation when a parameter type is incomplete. Key symbols are `A::clone`, `B::clone`, `Incomplete`, and the expected error text. Dependencies/integration: MS thunk emission limits under `-fno-rtti-data`. Risks/study notes: documents a current unsupported case rather than intended codegen.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-unprototyped.cpp`
Purpose: tests unsupported/late-supported unprototyped thunk forwarding cases where parameters or return types are incomplete or dependent, using variadic-style thunk signatures when needed. Important symbols are `A/B/C`, `B1/B2/S`, `DoNotInstantiate`, and `InstantiateLater`. Dependencies/integration: MS thunk emission, `musttail`, and vftable slot population with thunk symbols. Risks/study notes: helpful to separate “forward as varargs thunk is okay” from “return-adjusting with incomplete/variadic args is not” as seen in neighboring negative tests.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-thunks-variadic-return.cpp`
Purpose: negative test for unsupported return-adjusting thunk generation with variadic arguments. Key symbols are `A::clone`, `B::clone`, and the expected compile-time diagnostic. Dependencies/integration: same MS thunk machinery as above. Risks/study notes: pure capability boundary test.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-uneval-context-crash.cpp`
Purpose: smoke test that concepts/requires with lambda expressions in unevaluated context under MS compatibility do not crash. Key symbols are concept `C`, partial specialization `Widget<T>`, `Baz::test`, and `test()`. Dependencies/integration: C++20 concepts plus MS compatibility mode. Risks/study notes: success criterion is simple emission of `?test@@YAXXZ`.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-union-member-ref.cpp`
Purpose: verifies reference members inside a union are accessed as an extra load of the stored pointer-to-object. Key symbols are union `A { int*& ref; int** ptr; }` and functions `f1/f2/f3`. Dependencies/integration: Win32 MS extensions and union/reference lowering. Risks/study notes: good tiny example that a reference-typed union field is represented via pointer indirection in IR.

## `sources/llvm-project/clang/test/CodeGenCXX/ms-vdtors-devirtualization.cpp`
Purpose: checks when delete[] on final/known dynamic types can devirtualize to direct destructor loops instead of calling vector deleting destructors through the vtable. Important symbols are `A final`, `B` with final dtor, abstract `D`, and `case1`–`case4`. Dependencies/integration: MSVC delete[] lowering on x86/x64. Risks/study notes: contrast is the point: concrete final cases inline array destruction; abstract/polymorphic `D` still calls through the vtable.

## `sources/llvm-project/clang/test/CodeGenCXX/ms_struct.cpp`
Purpose: tests `__ms_struct__` layout/codegen on Darwin, especially virtual inheritance object layout and constructor field placement. Key symbols are `VBase`, `Base`, `Derived`, and the checked LLVM structural types and constructor GEP/store. Dependencies/integration: Microsoft struct layout attribute on non-Windows target. Risks/study notes: useful when studying layout divergence between host ABI and explicit MS layout mode.

## `sources/llvm-project/clang/test/CodeGenCXX/ms_wide_predefined_expr.cpp`
Purpose: verifies `__FUNCTION__` can be widened through macro concatenation into a UTF-16 string literal under MS extensions. Key symbols are macros `STR2WSTR` and function `func()`. Dependencies/integration: MS predefined expr spelling plus wide literal constant emission. Risks/study notes: check is mostly on the generated wide string global’s contents.

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-blocks.cpp`
Purpose: ensures MS ABI mangling for static locals inside blocks/lambdas remains unique across scopes, templates, inlines, member initializers, and default args. Important symbols are the many synthesized `?i@?...` globals stemming from block invokes in `b`, `f`, `g<T>`, `h`, `s`, and `t::u`. Dependencies/integration: blocks support plus MS name mangling on x86/x64 Windows. Risks/study notes: purely naming/linkage focused; great reference for how deeply nested block contexts are encoded.

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-ctor-abstract-vbase.cpp`
Purpose: regression test that constructors of abstract classes do not emit dead virtual-base construction/destruction paths on MS ABI, avoiding unresolved symbol references. Key symbols are abstract `A/B/C`, concrete `D`, and ctors `C::C` and `D::D` with `may_throw()`. Dependencies/integration: exceptions enabled, MSVC constructor model without separate complete/base ctors. Risks/study notes: central rule is “abstract class constructors skip virtual-base init because they can never be most-derived”.

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-preserve-none-cc.cpp`
Purpose: tests MS mangling for `__preserve_none__` calling convention on free functions, function pointers, internal-linkage functions, namespaced functions, methods, and parameter types. Key symbols are `f`, pointer `p`, namespace `n::f`, `S::m`, and overloaded `f` taking such a function pointer. Dependencies/integration: Windows mangler only. Risks/study notes: small ABI spelling coverage test.

## `sources/llvm-project/clang/test/CodeGenCXX/msabi-swiftcall-cc.cpp`
Purpose: similar mangling coverage for `__swiftcall__` and `__preserve_most__` across x86 and x64 Windows. Key symbols are `f/p`, `g/q`, namespace variants, and methods `S::m` and `T::m`. Dependencies/integration: calling-convention-specific mangling differences by target width. Risks/study notes: handy side-by-side reference for member-function encodings under alternate CCs.

## `sources/llvm-project/clang/test/CodeGenCXX/msvc-vector-deleting-dtors-sized-delete.cpp`
Purpose: checks vector deleting destructors compute and pass full array size to class/global sized `operator delete[]`. Key symbols are `Test`, its class-specific `operator delete[](void*, size_t)`, and `test()`. Dependencies/integration: x86/x64 MSVC vector deleting dtor ABI plus sized delete selection. Risks/study notes: the important detail is total-bytes calculation including cookie, not just element count.

## `sources/llvm-project/clang/test/CodeGenCXX/multi-dim-operator-new.cpp`
Purpose: regression test that multi-dimensional array `new` expressions lower to array allocation calls and construct elements correctly. Key symbols are `Foo`, typedef `T = Foo (*)[3][4]`, and functions `bar`, `bug`, `test`, `pr`, `main`. Dependencies/integration: generic C++ new[] codegen with constructors. Risks/study notes: only checks that `_Znam` is used; runtime printing is incidental.

## `sources/llvm-project/clang/test/CodeGenCXX/multi-versioning-internal-linkage.cpp`
Purpose: ensures target multiversioning artifacts for internal-linkage functions remain internal on both Linux and Windows. Key symbols are `static_target`, `static_dispatch`, anonymous-namespace counterparts, and `usage()`. Dependencies/integration: Linux ifunc/alias model versus Windows resolver-function lowering. Risks/study notes: linkage visibility is the whole point; behavior differs substantially by platform.

## `sources/llvm-project/clang/test/CodeGenCXX/musttail-noexcept-error.cpp`
Purpose: negative test that `[[clang::musttail]]` is rejected in a `noexcept` function if the tail callee is potentially throwing. Key symbols are `ThrowingFunc` and `TestThrowingCallee`. Dependencies/integration: frontend semantic check before IR generation. Risks/study notes: documents safety rule for musttail in `noexcept` contexts.

## `sources/llvm-project/clang/test/CodeGenCXX/musttail-noexcept.cpp`
Purpose: positive coverage for `musttail` in `noexcept` functions, including after a throwing call and in recursion. Key symbols are `NoexceptCallee`, `ThrowingFunc`, `TestNoexcept`, `TestMixedCallNoexcept`, and `TestRecursive`. Dependencies/integration: exceptions enabled, with terminate landing pad emitted only for the non-tail throwing call. Risks/study notes: useful contrast with the previous negative test.

## `sources/llvm-project/clang/test/CodeGenCXX/naked.cpp`
Purpose: verifies `__attribute__((naked))` member functions still emit a body containing raw asm and no normal prologue/epilogue expectations in IR. Key symbol is `TestNaked::NakedFunction`. Dependencies/integration: target-independent IR check with Windows and non-Windows runs. Risks/study notes: minimal smoke test; semantics beyond presence of inline asm are not asserted.

## `sources/llvm-project/clang/test/CodeGenCXX/namespace-aliases.cpp`
Purpose: compile-only smoke test for namespace aliases at global and local scope. Key symbols are `namespace B = A;` and local alias `namespace a = b;`. Dependencies/integration: semantic parsing only. Risks/study notes: no FileCheck; success is “no crash / no bad codegen side effect”.

## `sources/llvm-project/clang/test/CodeGenCXX/nested-base-member-access.cpp`
Purpose: compile-and-run style source testing nested base-member access and method calls across multiple inheritance. Key symbols are `M/Q/IQ/L/P/N` and `N::PR()`. Dependencies/integration: this prompt shows no FileCheck, so it mainly exercises normal member access lowering. Risks/study notes: useful reading example for inherited field lookup through several base layers, but assertions are implicit.

## `sources/llvm-project/clang/test/CodeGenCXX/new-alias.cpp`
Purpose: checks that an aliased global `operator new` still gets emitted as `_Znwm` aliasing `something`, and that ordinary `new int` calls through it. Key symbols are `something`, `operator new(size_t) __attribute__((alias("something")))`, and `pr16715`. Dependencies/integration: alias emission and builtin-new call formation on x86_64 Linux. Risks/study notes: regression target is frontend/backend interaction around builtin allocation symbols with aliases.

## `sources/llvm-project/clang/test/CodeGenCXX/new-array-init-exceptions.cpp`
Purpose: verifies partially initialized `new[]` with braced initializers correctly cleans up constructed elements and frees storage on constructor throw. Key symbols are `Throws`, `cleanup(int)`, and `cleanup()`. Dependencies/integration: exceptions enabled, array initialization loops, and EH landing pads. Risks/study notes: asserts shared lpad cleanup behavior across explicit and implicit remaining-element initialization.

## `sources/llvm-project/clang/test/CodeGenCXX/new-array-init.cpp`
Purpose: broad array-initialization codegen suite covering variable and constant bounds, C++20 paren-init, string-literal array init, aggregates, zero/value init, unknown bound deduction, and sanitizer interaction. Important symbols are many functions like `fn`, `const_exact`, `string_nonconst`, `aggr_sufficient`, `unknown_bound`, and the `CHECKCXX20`/`SIO` variants. Dependencies/integration: generic new[] lowering, memset/memcpy generation, and standard-version differences. Risks/study notes: dense reference for when Clang emits bounds checks, explicit stores, or bulk zero-fill/copy.

## `sources/llvm-project/clang/test/CodeGenCXX/new-infallible.cpp`
Purpose: checks `-fnew-infallible` adds `nounwind` to builtin `operator new` declaration while preserving nonnull return assumptions. Key symbol is global `new_infallible = new int`. Dependencies/integration: compiler option affects declaration attributes, not source semantics. Risks/study notes: test compares flag ordering too, ensuring the last option wins.

## `sources/llvm-project/clang/test/CodeGenCXX/new-operator-phi.cpp`
Purpose: compile-only regression for `new X(x ? a() : b())`, historically problematic around PHI formation and placement of ctor arguments relative to allocation. Key symbols are `X::operator new`, `X(int)`, `a()`, `b()`, and `b(int)`. Dependencies/integration: ordinary new-expression lowering. Risks/study notes: no IR checks; success is absence of diagnostics/assertions.

## `sources/llvm-project/clang/test/CodeGenCXX/new-overflow.cpp`
Purpose: verifies array `new` size computations use overflow intrinsics and correct sign/zero extension across many element shapes and index types. Important symbols are namespaces `test0`–`test9`, element typedefs including nested arrays, and cookies for non-trivial destructors. Dependencies/integration: generic array-allocation sizing on 32-bit target. Risks/study notes: primary study value is the exact sequence of `umul/uadd.with.overflow` and fallback `-1` size on overflow.

## `sources/llvm-project/clang/test/CodeGenCXX/new-with-default-arg.cpp`
Purpose: compile-only test for class-specific `operator new` overloads with default arguments and placement syntax. Key symbols are classes `A`, `B`, `C` and functions `x/y/z`. Dependencies/integration: overload resolution and argument completion for `new` expressions. Risks/study notes: no FileCheck; mainly guards against frontend mishandling default args in allocator calls.

## `sources/llvm-project/clang/test/CodeGenCXX/new.cpp`
Purpose: very broad baseline test for scalar/array new/delete codegen, placement new, nothrow new, zero/value init, class-specific allocators, builtin-vs-explicit operator calls, array cookies, warnings on mismatched delete, and several PR regressions. Important symbols span `t1`–`t13`, `Alloc`, namespaces `test15`, `PR10197`, `PR11523`, `PR11757`, `PR13380`, `N3664`, and `builtins`. Dependencies/integration: central coverage for generic C++ allocation codegen and builtin attribute assignment. Risks/study notes: this is the main “new expression cookbook”; many neighboring tests are focused slices of behavior first established here.

## `sources/llvm-project/clang/test/CodeGenCXX/new_hot_cold.cpp`
Purpose: tests special `operator new` overloads taking `__hot_cold_t` and verifies only implicit new-expressions receive builtin allocator attributes, while declarations remain `nobuiltin`. Important symbols are the various scalar/array/nothrow/aligned overloads and functions `hot_cold_new*`. Dependencies/integration: aligned allocation enabled plus attribute inference on builtin allocation calls. Risks/study notes: the key distinction is explicit `operator new(...)` call vs `new (...) T` syntax.

## `sources/llvm-project/clang/test/CodeGenCXX/no-const-init-cxx2a.cpp`
Purpose: verifies some C++20 globals involving `new int` and reference members cannot be constant-initialized and therefore need runtime init functions. Key symbols are `p`, `d`, and `g`. Dependencies/integration: C++20 constant initialization rules. Risks/study notes: the presence of exactly two `__cxx_global_var_init` functions is the observed outcome.

## `sources/llvm-project/clang/test/CodeGenCXX/no-elide-constructors.cpp`
Purpose: checks `-fno-elide-constructors` forces copy/move construction of return values, while normal builds can elide them, across several targets/address spaces. Key symbols are `X` and `Test()`. Dependencies/integration: copy elision rules, C++98 vs C++11 move behavior, and non-default alloca address spaces for AMDGPU/SPIR-V. Risks/study notes: destructor calls may still appear in elided runs due to dead guarded paths, as noted inline.

## `sources/llvm-project/clang/test/CodeGenCXX/no-exceptions.cpp`
Purpose: verifies a function with old-style dynamic exception specification compiles as `nounwind` when exceptions are disabled and emits a direct `call`, not `invoke`. Key symbols are `f() throw(int)` and `g()`. Dependencies/integration: no-exceptions mode on Darwin. Risks/study notes: this is really about IR exception edges, not about dynamic exception spec semantics themselves.

## `sources/llvm-project/clang/test/CodeGenCXX/no-lto-unit.cpp`
Purpose: checks `-fno-lto-unit` suppresses LTO type metadata even under ThinLTO. Key symbols are class `A` and factory `f()`. Dependencies/integration: bitcode flags and metadata emission. Risks/study notes: assertion is intentionally negative: no `!type` metadata and block analyzer flag `op0=0`.

## `sources/llvm-project/clang/test/CodeGenCXX/no-odr-use.cpp`
Purpose: verifies certain constexpr/static-member uses avoid odr-use and can be folded to private constants, while C++20 changes emission for constexpr static data members. Key symbols are `A a` inside `f(int)` and `PR42276::State::m`. Dependencies/integration: constant evaluation plus standard-version-dependent emission. Risks/study notes: compare C++11 private `.const` materialization versus C++20 linkonce-odr definition.

## `sources/llvm-project/clang/test/CodeGenCXX/no-opt-volatile-memcpy.cpp`
Purpose: checks aggregate assignments involving volatile subobjects stay as volatile `llvm.memcpy` and are not optimized into field stores. Key symbols are `s`, global `gs`, wrapper `s1`, derived `d`, and functions `foo/fee/gorf`. Dependencies/integration: volatile semantics in aggregate copy lowering. Risks/study notes: important because volatile member presence taints whole-aggregate copy strategy.

## `sources/llvm-project/clang/test/CodeGenCXX/no-unique-address-2.cpp`
Purpose: verifies move-construction of a type with `[[no_unique_address]]` members only bulk-copies the truly overlapping trivial bytes and separately moves non-trivial zero-sized members. Key symbols are `TriviallyCopyable`, `NonTriviallyCopyable`, and `Foo`. Dependencies/integration: C++20 layout plus special-member synthesis. Risks/study notes: exact memcpy size `4` is the point: only `int i` is trivially copied.

## `sources/llvm-project/clang/test/CodeGenCXX/no-unique-address-3.cpp`
Purpose: fdump-record-layouts and LLVM type test for many `[[no_unique_address]]` layout corner cases involving empties, bitfields, unions, enums, final classes, padding, and nested anonymous unions. Important symbols are `Second`, `Foo`, `Bar`, `IntFieldClass`, `UnionClass`, `NoBaseField`, `Union2Class`, and `Q`. Dependencies/integration: C++20 layout engine and LLVM record type lowering on AArch64. Risks/study notes: best treated as a layout reference suite; offsets and “dsize/nvsize” details are intentionally pinned.

## `sources/llvm-project/clang/test/CodeGenCXX/no-unique-address.cpp`
Purpose: runtime-initialization and access test for `[[no_unique_address]]` fields, including overlapping empty members, packed/padded members, TBAA on later-declared fields, non-trivial init, and placement new on tuples with zero-sized boxes. Important symbols are `B/E/HasEmpty/HasEmptyDuplicates/FieldOverlap/LaterDeclaredFieldHasLowerOffset`, `_box<T>`, and `placement_new_struct()`. Dependencies/integration: C++20 layout plus global initializer emission and alias analysis metadata. Risks/study notes: especially useful for seeing that zero-sized fields affect offsets/reference identity without necessarily appearing in LLVM storage.

## `sources/llvm-project/clang/test/CodeGenCXX/no_destroy.cpp`
Purpose: checks `[[clang::no_destroy]]` suppresses atexit/tlv-atexit registration for globals, statics, and TLS objects while still allowing constructor cleanup on exception during initialization; `[[clang::always_destroy]]` forces normal destruction. Important symbols are `nt1`–`nt4`, arrays of `NonTrivial3`, and functions `f/g/h/i`. Dependencies/integration: Darwin destruction registration APIs and exception-enabled/disabled variants. Risks/study notes: key distinction is “no registered destruction” versus “still run cleanup if construction itself fails”.

## `sources/llvm-project/clang/test/CodeGenCXX/noescape.cpp`
Purpose: verifies `__attribute__((noescape))` propagates to IR as `captures(none)` on parameters in ctors, methods, virtual calls, operator new, lambdas, function pointers, and block captures with byref references. Important symbols are `S`, placement `operator new`, `test0`–`test3`, and `TestByref::test`. Dependencies/integration: Clang parameter-attribute lowering and blocks support. Risks/study notes: good cross-feature survey of where `noescape` survives past the frontend.

## `sources/llvm-project/clang/test/CodeGenCXX/noexcept.cpp`
Purpose: ensures a throwing path out of a `noexcept` function routes through `__clang_call_terminate`, including `__cxa_begin_catch` before `std::terminate`. Key symbols are `test0::A`, `test0::foo`, `test0::test()`, and helper `__clang_call_terminate`. Dependencies/integration: C++11 exceptions and `noexcept` semantics on Itanium ABI. Risks/study notes: the terminating landing pad intentionally has no normal cleanup path.

## `sources/llvm-project/clang/test/CodeGenCXX/noinline-template.cpp`
Purpose: regression test that `noinline` on an out-of-line template member definition survives instantiation. Key symbols are `Vector<T>::growStorageBy` and `foo()`. Dependencies/integration: template instantiation plus function attribute propagation. Risks/study notes: tiny but valuable for attribute-dropping bugs.

## `sources/llvm-project/clang/test/CodeGenCXX/non-const-init-cxx2a.cpp`
Purpose: verifies a global object with constexpr ctor but non-trivial constexpr dtor still gets dynamic destruction registration because its stored state may change. Key symbols are `B` and global `b`. Dependencies/integration: C++20 initialization/destruction rules on Darwin. Risks/study notes: complements `no-const-init-cxx2a.cpp`: construction can be constant, destruction still needs runtime handling.

## `sources/llvm-project/clang/test/CodeGenCXX/nonconst-init.cpp`
Purpose: simple check that a global initializer invoking `a()` is emitted as runtime initialization. Key symbols are function `a()` and global `x`. Dependencies/integration: standard global init lowering. Risks/study notes: small smoke test for non-constant aggregate initialization.

## `sources/llvm-project/clang/test/CodeGenCXX/nrvo-noreturn.cpp`
Purpose: compile-only regression for a function that calls a `noreturn` routine before a local NRVO candidate and return statement. Key symbols are `abort()`, `CoinModelLink`, and `CoinModel::firstInQuadraticColumn()`. Dependencies/integration: control-flow analysis around NRVO candidates. Risks/study notes: no checks; success is avoiding crashes/miscompilation in unreachable-return scenarios.
