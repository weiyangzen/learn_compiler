## `sources/llvm-project/clang/test/CodeGenCXX/mangle-lambdas.cpp`
Purpose: large Itanium ABI regression file for lambda mangling and linkage across inline functions, inline variables, variable templates, default arguments, member defaults, static data member initializers, nested templates, varargs lambdas, captures, and local/defaulted lambdas. Important symbols include `inline_func`, `inline_var`, `var_template`, `StaticMembers`, `func_template`, `pr63271foo`, `pr86240_schedule_coro`, `nonLocalVarTemplate`, and helpers `side_effect`, `accept_lambda`, `ExternalVariable`; config is `%clang_cc1` on `x86_64-apple-macosx10.7.0` with `FileCheck`. Integration role: locks down call-operator names plus `linkonce_odr` vs `internal` linkage in cases that may cross translation units or template instantiations. Risk/study: lambda numbering is very context-sensitive, especially for default arguments, inline entities, and nested dependent lambdas.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-literal-suffix.cpp`
Purpose: tests Itanium encodings for literal suffixes inside dependent constant expressions used in array extents. Key templates `g3`-`g6` cover `5.0`, `5.0L`, `5`, and `5L`; triples `mips-none-none` and `powerpc64-none-none` distinguish two `long double` encodings via `FP64` vs `FP128`. Integration role: validates that literal kind and target-specific `long double` format are preserved in mangled names. Risk: easy place for constant-folding or type-canonicalization bugs to erase suffix distinctions.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-anonymous-unions.cpp`
Purpose: verifies mangling of local static anonymous-union members and numbering of repeated member names. `f0()` creates several anonymous unions with members `a/c/e`, including one in a dead `if (0)` branch, and `nop()` covers nested empty anonymous unions. Integration role: ensures local static data emitted from anonymous unions gets stable unique names under Itanium. Risk/study: omitted/dead scopes still affect numbering logic, so this is mainly a collision-avoidance regression.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-class-names.cpp`
Purpose: tests local class constructor naming when the same class name `SSSS` appears in multiple nested scopes. `FUNC`, `GORF`, `OmittingCode`, and `LocalAnonStruct` check block-local numbering, omitted dead-code scopes, and anonymous local structs with member functions. Integration role: protects local-name disambiguation for constructor symbols and local unnamed types. Risk: small changes in scope numbering can silently rename emitted constructors.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-class-vtables.cpp`
Purpose: exercises vtable/typeinfo mangling for local classes with virtual functions defined inside functions and member functions. `G()` and `J::K()` each declare local `struct C : I` variants, forcing distinct vtables, typeinfos, ctors, and virtual method symbols. Integration role: checks that repeated local class names in different blocks still get distinct RTTI/vtable names and method numbering. Risk/study: local virtual classes combine two fragile areas, local naming and RTTI emission.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-classes-nested.cpp`
Purpose: tests deeply nested local-class name construction. `L1()` nests local `struct S` inside local `struct S::L2()` twice, `F()` checks nested class members inside local classes, and `H()` forces a local derived class with a vtable. Integration role: validates full qualification chains for nested local scopes and repeated short names. Risk: repeated `S`/`L2`/`L3*` identifiers make numbering bugs easy to miss without explicit checks.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-long-double.cpp`
Purpose: single-purpose check that `long double` mangles as `g` on several Linux PowerPC/S390 targets. Only symbol is `void f(long double)`. Integration role: guards fundamental-type code selection across triples. Risk is low but ABI-visible if target classification changes.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-mingw.cpp`
Purpose: MinGW naming smoke test showing ordinary C++ functions still mangle while Windows entrypoint names remain plain. `func` should mangle to `_Z4funcv`, while `main`, `wmain`, `WinMain`, `wWinMain`, and `DllMain` remain undecorated on `x86_64-w64-mingw32`. Integration role: protects frontend special-casing for well-known entrypoints. Risk: target-specific entrypoint exceptions are easy to regress during generic mangler changes.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-abi-examples.cpp`
Purpose: Microsoft ABI local-class example suite using nested local classes with virtual destructors. `A::foo`, inline `foo`, `C::D`, and `E::baz` check local vftable/typeinfo names and a version split between MSVC 2013 and 2015. Integration role: documents and locks Clang compatibility with real MSVC local-scope numbering. Risk/study: numbering around nested functions and local classes differs by compatibility version.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-arg-qualifiers.cpp`
Purpose: exhaustive MS ABI parameter mangling table for cv/restrict qualifiers, pointer qualifiers, references, arrays, rvalue references, function pointers, backreferences, typedefs, and VLA-like parameters. Important symbols are the many `foo_*`, `mangle_*`, `ret_fnptrarray`, `pr23325`, and `vla_arg` cases; both 32-bit and 64-bit MS ABIs are checked. Integration role: broad regression net for `MicrosoftMangle` type serialization and backref reuse. Risk: tiny qualifier-handling changes can fan out into many distinct mangling regressions.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-return.cpp`
Purpose: large C++17 MS ABI test for deduced return types: `auto`, `const/volatile auto`, `auto*`, function-pointer auto, `auto&`, `auto&&`, `decltype(auto)`, lambdas with deduced returns, trailing returns, address-space pointers, and member pointers. Key templates are `AutoT`, `PtrAutoT`, `FuncPtrAutoT`, `RefAutoT`, `DecltypeAutoT`, `AutoMemberDataPtrT`, and `AutoMemberFuncPtrT`; config uses MSVC compatibility 19.20 with delayed template parsing. Integration role: separates template deduced-return mangling from non-template cases and preserves Clang’s historical lambda scheme. Risk/study: void qualifiers, reference collapse, and lambda return spelling are the main sharp edges.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates-memptrs.cpp`
Purpose: checks post-19.14 MSVC-style mangling for `auto` NTTP member pointers. `AutoParmTemplate` and `AutoFunc` are instantiated with `&S::f`, `&M::f`, `&V::f`, `&S::a`, `&M::a`, and `&V::a` to cover single, multiple, and virtual inheritance. Integration role: ensures member-pointer structure is explicitly encoded in newer compatibility modes while preserving old spellings under `BEFORE`. Risk: inheritance-model details are ABI-critical and version-gated here.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates-nullptr.cpp`
Purpose: minimal MS ABI regression for `auto` NTTP `nullptr`. `AutoParmTemplate<nullptr>` and `AutoFunc<nullptr>()` compare old vs new compatibility spellings. Integration role: isolates the null-pointer path from the broader `auto` NTTP tests. Risk is mostly version-skew in one special constant form.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-auto-templates.cpp`
Purpose: broad MS ABI coverage for `auto` NTTPs over integers, chars, signed/unsigned 64-bit extrema, packs, object pointers, and function pointers. Key templates are `AutoParmTemplate`, `AutoParmsTemplate`, and `AutoFunc`; globals/functions `i`, `j`, `Func`, and `Func2` provide pointer targets. Integration role: foundational check for value formatting and pack ordering before/after the newer MSVC compatibility scheme. Risk/study: signedness and large-value formatting are especially easy to get wrong.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-back-references-pr13207.cpp`
Purpose: stress-tests MS ABI backreference compression and performance, especially around PR13207. It uses many nested templates (`A/B/C/D/F/I/J/K`), namespace variations, function-template recursion (`fn_space::fun_tmpl_recurse`), and extremely deep alias towers (`Fooob`, `Food`, `Fooe`) including an md5-hashed fallback case. Integration role: verifies both correctness and that mangling stays fast for huge repeated structures. Risk: wrong cache reuse can silently shorten to the wrong name, and poor algorithms can explode compile time.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-back-references.cpp`
Purpose: focused MS backreference suite over ordinary parameters, structs, function pointers, namespace names, statics, reference-temporary names, and thread-safe-static helper names. Important symbols include `NS::RT1`, `f1`-`f7`, `g1`-`g4`, `h1`-`h3`, `ManyParams`, and `NS::TSS0::singleton`. Integration role: protects backref emission without colliding with compiler-generated `$RT` and `$TSS` helper spellings. Risk/study: synthetic internal names share the same namespace as user spellings, so cache pollution matters.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx11.cpp`
Purpose: umbrella MS C++11 mangling suite. It covers function-type cv/ref qualifiers, `auto`, `char16_t`/`char32_t`, lvalue/rvalue refs, `nullptr_t`, enum underlying types, local lambdas/statics, literal operators, variadic packs, alias templates, unnamed types/enums, `__unaligned`, and inconsistent tag kinds; one run also checks debug-info names. Integration role: broad compatibility bed across MSVC 2013/2015 behavior. Risk: local-scope numbering and unnamed-type naming are the most fragile areas.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx14.cpp`
Purpose: MS C++14 additions around variable templates, auto-deduced locals returning unnamed/local types, templated local lambdas, `nullptr` PMD NTTPs, repeated-address NTTPs, and `__unaligned` variable templates. Key symbols are `x<T>`, `FunctionWithLocalType`, `LambdaWithLocalType`, `TemplateFuncionWithLocalLambda`, `WithPMD`, and `Zoo`. Integration role: captures how deduced-return entities expose internal local types in symbol names. Risk: version-dependent numbering of local lambda scopes remains a compatibility hotspot.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-cxx17.cpp`
Purpose: small MS C++17 test for structured bindings and inline generic lambdas. Structured bindings from `f()` force synthesized decomposition helpers (`$S1`, `$S2`, `$S4`), and `i1`/`i2` verify that two inline generic lambdas with the same shape still get distinct types and template call-operators. Integration role: checks newly synthesized implementation names, not just user-written declarations. Risk: collisions between repeated inline synthetic entities.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-exception-spec.cpp`
Purpose: tests MS ABI behavior for `noexcept` in function types across language modes and compatibility settings. `a`/`c` should only change under C++17 compatibility, while ordinary `nochange()` and `d(int())` do not; class templates `e<T(U...) noexcept>` and `f<T(U...)>` extend the check into virtual methods. Integration role: locks the boundary where `noexcept` becomes part of type mangling. Risk: easy to over-apply to all noexcept functions instead of only noexcept function types.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-matrix.cpp`
Purpose: MS ABI mangling and RTTI test for Clang `matrix_type` extensions under exceptions. Typedefs `m4x4f`, `m2x2f`, `m4x4i`, and `m2x2i`, plus `thow`, `foo*`, and `rfoo*`, verify EH typeinfo names and parameter/return spellings. Integration role: ties custom matrix-type names to both function ABI and exception metadata. Risk: custom builtin-like types often have separate mangling paths that can drift apart.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-md5.cpp`
Purpose: verifies MS ABI md5 hashing of overlong symbol names, including exact threshold behavior. Macro-generated identifiers of length 4088/4089 and a very long class `Y4095` exercise ordinary globals, RTTI aliases, and version-dependent EH constructor-vector helper names under `THROW`. Integration role: guards both the hash cutoff and long-name helper naming in exception support. Risk/study: off-by-one thresholds or compatibility-version splits can rename large symbols globally.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-ptrauth.cpp`
Purpose: tests MS ABI spelling for pointer-authenticated pointer types on AArch64 Windows. `S<int * __ptrauth(...)>`, `foo(int * __ptrauth(...) *)`, and `template void foo<...>` cover globals, function params, and template arguments. Integration role: niche but ABI-relevant support for ptrauth qualifiers in mangled types. Risk: these qualifiers are easy to drop during canonicalization or substitution.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-return-qualifiers.cpp`
Purpose: exhaustive MS ABI matrix for return-type qualifiers across scalars, pointers, references, classes, templates, enums, structs, member pointers, function pointers, and `__restrict`. Symbols `a1`-`h1` deliberately vary only return type to lock the encoding rules down. Integration role: complements the argument-qualifier suite by checking a distinct, MS-specific return-type space. Risk: return-type qualifiers are frequently stripped by generic type canonicalization unless handled carefully.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-string-literals.cpp`
Purpose: very large MS ABI test for string-literal global naming across almost every 1-byte value, wide/UTF literal kinds, long literals, and boundary lengths. The globals are the test surface; no behavior matters except the emitted `??_C@...` symbol names and a note about `ConstantStringMap` reuse for equal data with different desired manglings. Integration role: locks literal-encoding tables and max-inline-data thresholds. Risk/study: deduplication can mask wrong names, and multiple character widths share similar payloads.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-template-callback.cpp`
Purpose: tests template partial specialization mangling when the template argument is a callback signature, function pointer, block pointer, or member-function pointer. `C<Ret(void)>`, `C<Ret(*)(void)>`, `C<Ret(^)(void)>`, `C<void (Z::*)(void)>`, plus `WrapFnPtr`/`WrapFnRef`, exercise several callable categories under MS ABI. Integration role: ensures callback forms remain distinguishable even when their type syntax is close. Risk: block pointers are Clang-only here, so compatibility is internal rather than MSVC-derived.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates-memptrs-2.cpp`
Purpose: targeted MS member-pointer NTTP file with explicit inheritance attributes and full-generality pointer-to-member mode. Templates `J` and `K` test null member-function and member-data pointers across `__single_inheritance`, `__multiple_inheritance`, `__virtual_inheritance`, and unknown inheritance; `ClassTemplate<&MostGeneral::h>` checks vbptr-offset encoding. Integration role: isolates inheritance-model-dependent member-pointer encodings from broader template noise. Risk: null values and vbptr offsets are both special cases.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates-memptrs.cpp`
Purpose: broader MS template member-pointer suite for both data and function member pointers. `ReadField` and `CallMethod` are instantiated over `S/M/V/U/O`, anonymous-union injected fields, virtual thunks, negative non-virtual offsets, and null member pointers. Integration role: verifies constant member-pointer encoding, thunk naming, and several documented MSVC quirks that Clang intentionally does or does not follow. Risk/study: virtual/non-primary-base cases are the main places where names become non-obvious.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-templates.cpp`
Purpose: wide MS template mangling suite for types, cv-qualified types, arrays, function types, integral NTTPs, variadics, template-template params, GUID NTTPs, friend-injected definitions, `__int128` on x64, C++20 float/subobject/member-pointer NTTPs, and array decay edge cases. Key symbols include `Class`, `BoolTemplate`, `IntTemplate`, `UUIDType*`, `VariadicClass`, `Thing`, and several `f(...)` overloads gated by `__cplusplus`. Integration role: main regression bed for general MS template argument serialization. Risk: many intentionally ambiguous or collision-prone cases live here, especially C++20 pointer/subobject NTTPs.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-thunks-covariant.cpp`
Purpose: focused MS x64 test for covariant-return thunk naming. In `t1`, `C::f` overrides both `A::f` and `B::f`, and the file checks the main implementation plus the distinct vftable slot method and return-adjusting thunk. Integration role: ensures covariant thunk symbols and slot-specific names remain stable. Risk: one override can legitimately produce multiple related symbols, so missed emissions are easy.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-vector-types.cpp`
Purpose: MS ABI RTTI/mangling coverage for Intel vector builtins and Clang ext-vector types under exceptions. `thow` checks typeinfo helper names for `__m64`, `__m128*`, `__m256*`; `foo*`/`rfoo*` check parameter and return spellings; `foov8hi`, `foovi4b`, and `foovf3` cover Clang’s custom `__clang::__vector` path. Integration role: keeps function ABI and EH metadata consistent for vector extensions. Risk: builtin and custom vector types do not share exactly the same naming rules.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms.cpp`
Purpose: baseline MS ABI smoke suite spanning namespaces, anonymous namespaces, statics, operators, arrays, function pointers, blocks, entrypoints, overloaded new/delete, pass-object-size attributes, `_Atomic`, `_Complex`, `_Float16`, inline locals with unnamed types, and many linkage/calling-convention cases. Important symbols include `foo`, `bar`, `alpha`, `beta`, `extern_c_func`, `OverloadedNewDelete`, `TypedefNewDelete`, `PassObjectSize::*`, and `Atomic::f`. Integration role: catch-all regression bed for core MS mangling plus Clang extensions. Risk: breadth is the main issue; failures need to be localized by comment block.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-neon-vectors.cpp`
Purpose: checks target-specific Itanium names for NEON vector typedefs on ARM32 vs AArch64, with optional BF16 and MFloat8 features. Functions `f1`-`f14` verify that typedefs like `int32x2_t`, `poly8x16_t`, `float64x2_t`, `bfloat16x4_t`, and `mfloat8x16_t` map to the right ABI builtin vector names. Integration role: protects target lowering from frontend typedef spelling. Risk: feature-gated element types (`bf16`, `mfloat8`) add target-conditional branches that can drift.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-nttp-anon-union.cpp`
Purpose: C++20 structural NTTP test for objects containing anonymous unions/structs/bases. `wrapper1`-`wrapper6` plus `dummy<auto>` cover zero-initialized and explicitly initialized values, and the file checks both raw manglings and demangled forms via `llvm-cxxfilt`. Integration role: validates how Clang selects the meaningful member path inside anonymous aggregates for NTTP serialization. Risk/study: anonymous members make “which field name is canonical” the core ABI question.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-nullptr-arg.cpp`
Purpose: minimal Itanium NTTP check for `nullptr` in pointer, member-data-pointer, and dependent-pointer template arguments. `IP<nullptr>`, `PM<nullptr>`, and `DependentTypePtr<int*, nullptr>` are the key cases. Integration role: keeps null template arguments canonical. Risk is small but visible in overload/link identity.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ptr-size-address-space.cpp`
Purpose: compares Itanium vs MS mangling for Microsoft pointer-size/address-space qualifiers `__ptr32`, `__ptr64`, and `__uptr`. `f0`-`f3` cover params and returns on `x86_64-linux-gnu` and `x86_64-windows-msvc`. Integration role: documents that the same source extension is encoded very differently across ABIs. Risk: frontend type lowering may accidentally normalize these away on one side.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ref-qualifiers.cpp`
Purpose: Itanium C++11 test for ref-qualified member functions and member-function-pointer/template types. `X::f`, `X::g`, and `X::h` check direct symbol spellings for `&`, `&&`, and `const &&`; free functions `f` and `g` check the corresponding type encodings. Integration role: protects a small but ABI-relevant extension to function types. Good study file for the `R`/`O`/`K` qualifiers in mangled output.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-requires.cpp`
Purpose: Itanium C++20 regression for requires-expression mangling. `f` and `g` encode simple, compound, type, and nested requirements; namespaces `GH147650`, `GH123854`, and `GH100774` extend this to requires inside lambdas and dependent captures. Integration role: ensures constraints contribute stable name components when they are part of a signature. Risk: AST-shape changes in requires lowering can rename templated entities unexpectedly.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-std-externc.cpp`
Purpose: checks interaction between `extern "C"` classes and namespace/template mangling, plus the special `std` substitution. `NS::C` is declared inside `extern "C"` and used as a template argument to `NS::D<T>::i`; the same source is built once with `NS=std` and once with `NS=n`. Integration role: confirms that only top-level `std` gets `St` substitution. Risk: language linkage should not erase namespace identity in template names.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-subst-std.cpp`
Purpose: Itanium substitution test focused on standard-library abbreviations and RTTI/vtable names. It defines toy `std::allocator`, `basic_string`, `basic_ios`, `basic_istream`, `basic_ostream`, and `basic_iostream`, then checks names like `Sa`, `Sb`, `Ss`, `Si`, `So`, `Sd`, plus vtables/VTTs and `std::set_terminate`. Integration role: protects special substitutions for standard library types without over-applying them to non-`std` lookalikes. Risk: nested namespace `N::std` is the explicit false-positive guard.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-subst.cpp`
Purpose: general Itanium substitution coverage for repeated namespaces, types, refs/cv, member pointers, typedef-derived names, nested templates, and construction vtable names. Key symbols include multiple `f` overloads, `f1`/`f2`, `NS::ft3`, `ManglePrefix::f`, and `MangleCtorVTable::Inst`; one run compares current ABI to `-fclang-abi-compat=19`. Integration role: keeps substitution compression correct and stable across compatibility modes. Risk/study: substitution bugs often still produce valid-looking but different symbols.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-system-header.cpp`
Purpose: tiny regression proving that being lexed from a system header does not change mangling. The tested symbols are placement `operator delete(void*, void*)` and `bar()`, both inside a `#line` region marked as system header. Integration role: protects against source-location-dependent name changes. Risk is low but historically real.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-template.cpp`
Purpose: very large Itanium template mangling suite covering NTTPs, function/object/member pointers, dependent expressions, local statics in templates, integer-sequence builtins, decltype/unresolved names, unnamed types, address spaces, structured bindings, built-in type traits, and many historical bugs. The numbered namespaces `test1` through `test63` isolate distinct rules; examples include function pointer NTTPs, expression mangling, `__make_integer_seq`, dependent destructor syntax, operator names, and structured binding references. Integration role: this is a primary `ItaniumMangleContext` regression bed. Risk/study: use the namespace number comments as the unit of analysis; the file is intentionally heterogeneous.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-this-cxx11.cpp`
Purpose: compares two source forms that both depend on `this` inside trailing-return `decltype`. `A::f` uses implicit member access `b.f<U>()`, while `A::g` uses explicit `this->b.f<U>()`; `main` forces instantiation of both. Integration role: ensures unresolved-name mangling preserves the original source form. Risk: semantic equivalence does not imply mangling equivalence here.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-unnameable-conversions.cpp`
Purpose: tests conversion-operator mangling when the target type is hard to spell directly after substitution. `S` defines conversion operators to `id<T[N]>&` and `id<T (U::*)()>() const`, and `f()` uses both. Integration role: protects array-reference and member-function-pointer conversion spellings under Itanium. Risk/study: alias-template expansion can obscure the actual unnameable target shape.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-unnamed.cpp`
Purpose: Itanium regressions for unnamed local/static structs and unions, including anonymous derived classes, anonymous unions in function scope, typedef-for-anonymous-tag interactions, and volatile unnamed-type member functions. Key symbols are `f2`, `A::a`, `f5`-`f7`, `make_test8`, and `Test9`. Integration role: mostly “don’t crash and keep local unnamed entities distinct” coverage; comments explicitly note some remaining FIXME-quality manglings. Risk: unnamed types often lack linkage, so this file also checks that codegen remains robust when exact names are less semantically important.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-valist.cpp`
Purpose: cross-target test showing `va_list` mangles according to the target ABI’s underlying representation. `test1::test1` and `Test2::test2` are compiled for ARM AAPCS/APCS, MIPS, x86, and x86_64 and expect `St9__va_list`, `Pv`, `Pc`, or `P13__va_list_tag`. Integration role: ensures typedef lowering feeds the mangler correctly per target ABI. Risk: this is a good reminder that source spelling `va_list` is not ABI-stable.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-variadic-templates.cpp`
Purpose: compact Itanium suite for pack mangling. `f0`-`f10` cover template argument packs, function parameter packs, pack expansions in tuple-like types, function types, non-type packs, template-template packs, and arrays sized by `sizeof...`; one case is marked FIXME. Integration role: good focused reference for `J...E`, `Dp...`, and pack-expansion syntax in manglings. Risk: array/pack interaction still has at least one known incorrect encoding.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-win-ccs.cpp`
Purpose: Itanium-on-Windows-GNU test for Windows calling conventions when they appear in function types, references, member pointers, and templates. `func_as_ptr`, `funcRefType`, `memptrCCType`, `templateFnType`, `fnTemplate`, and `fnTempReturn` check `stdcall`/`fastcall`; a comment records a known `thiscall` limitation. Integration role: bridges Windows calling-convention decorations with Itanium type mangling. Risk: defaults differ between free function types and member-pointer contexts.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-win64-ccs.cpp`
Purpose: contrasts Win64 and Linux Itanium handling of `sysv_abi` and `ms_abi` in function-pointer types. `func_as_int` and `useThem()` show that only the non-default ABI gets encoded on each target. Integration role: documents that calling-convention mangling is target-default-sensitive, not purely attribute-sensitive. Risk: same source produces intentionally different names across host ABIs.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-windows.cpp`
Purpose: cross-checks MS vs Itanium-on-Windows naming for `__stdcall`, `__fastcall`, `extern "C"`, `__pascal`, methods, statics, and overloaded operators. Symbols `f1`-`f5`, `Foo::foo`, `Foo::bar`, and `operator++(Foo&)` show both decorated external names and mangled type identities. Integration role: protects backend symbol decoration on Windows targets independent of the main C++ ABI. Risk: operator and member-function cases are where calling-convention decoration is easiest to misplace.

## `sources/llvm-project/clang/test/CodeGenCXX/mangle.cpp`
Purpose: broad Itanium baseline suite spanning namespaces, templates, non-type args, overloaded operators, blocks, anonymous locals, decltype, address spaces, unresolved names, structured bindings, builtin traits, and numerous PR regressions. Important symbols are distributed across top-level overloads, `ft*` templates, `Expressions::*`, and many `test*` namespaces with one focused ABI edge each. Integration role: catch-all regression bed for normal Itanium mangling on Apple x86_64 with blocks enabled. Risk/study: this file is best read namespace-by-namespace because it intentionally mixes many unrelated rules.

## `sources/llvm-project/clang/test/CodeGenCXX/matrix-casts.cpp`
Purpose: IR-generation test for matrix element-type conversions rather than pure mangling. `matrix_4_4`/`matrix_5_5`, the many `Cast*` functions, and `Foo`/`Bar` constructor calls verify exact LLVM ops like `sext`, `zext`, `trunc`, `sitofp`, `uitofp`, `fptosi`, `fptoui`, and `fptrunc`, plus matrix parameter passing to constructors. Integration role: binary-tooling relevant because matrix types lower to vector IR and constructor ABI must match. Risk: signedness and width conversions are the main failure mode.
