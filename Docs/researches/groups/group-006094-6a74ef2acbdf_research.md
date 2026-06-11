## `sources/llvm-project/clang/test/SemaTemplate/dependent-names.cpp`
Purpose: broad regression suite for dependent-name lookup, qualification, ADL, injected-class-name use, `template` disambiguator rules, and dependent base/member access. Key symbols include `Base`/`Derived*`, `PR10053` ADL cases, `DependentUnresolvedUsingTemplate`, `TransformDependentTemplates`, and `TransformNestedName`; integration is through `-verify` diagnostics on instantiation and lookup paths, with risk concentrated in parser heuristics and delayed lookup producing wrong candidate selection or bogus notes.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-sized_array.cpp`
Purpose: checks dependent array bound sizing and initializer-derived array sizes inside function templates. Key symbols are `f`, `f1`, and `PR13788::S`; integration is straightforward semantic instantiation of array extents, with risks around zero-length extension warnings, negative bound diagnostics, and template-dependent aggregate initialization.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-template-recover.cpp`
Purpose: recovery test for missing `template` keyword before dependent template names, especially in ambiguous `<` parsing contexts. Key symbols are `X::f`, `not_missing_template`, `Y::g`, `PR9401`, and `templ_spec`; integration is parser/Sema error recovery under `-verify`, with risk in choosing the right tokenization heuristic and preferring “missing `template`” over unrelated parse errors.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-type-identity.cpp`
Purpose: validates canonical type identity for dependent types per `[temp.type]`, especially for aliases, nested dependent types, and namespace qualification variants. Key symbols are `X1::f0`-`f8`, `N::X2`, and follow-up regressions like `PR18275` and `PR21289`; integration is via redeclaration equivalence and overload merging, with risk in canonicalization of dependent aliases and pack-expanded alias types.

## `sources/llvm-project/clang/test/SemaTemplate/dependent-typos-recovery.cpp`
Purpose: ensures typo correction on a base object (`bilder` vs `builder`) does not cascade into bogus “missing `template`” errors, and checks dependent template argument deduction in `PR48339`. Key symbols are `B::f`, `builder`, `S::g`, and `S::f`; integration is diagnostic quality, with risk in typo recovery poisoning later template parsing.

## `sources/llvm-project/clang/test/SemaTemplate/derived.cpp`
Purpose: tests deduction and conversion behavior through template-derived classes plus several instantiation-time incomplete-type failures. Key symbols are `vector`/`vector2`, `Foo`/`Foo2`, and regression namespaces `rdar13267210`, `PR16292`, `rdar14183893`; integration is overload deduction and class instantiation, with risk in base conversion visibility and delayed completeness checks.

## `sources/llvm-project/clang/test/SemaTemplate/destructor-template.cpp`
Purpose: covers dependent destructor syntax, explicit destructor calls with `template` qualification, and invalid templated destructor declarations. Key symbols are `destroy_me`, `PR6152::X::f`, `cvquals::f`, `PR7904`, `PR16852`, and `GH159630`; integration is parser/Sema handling of destructor names in dependent contexts, with risk in destructor-name lookup and rejecting illegal template destructors without misparsing.

## `sources/llvm-project/clang/test/SemaTemplate/diagnose-enable-if-t.cpp`
Purpose: verifies specialized diagnostics for failed `enable_if_t`-style substitution, including libc++-style aliases and cases that should fall back to generic “disabled by enable_if”. Key symbols are custom `std::enable_if_t`, `__enable_if_t`, `_EnableIf`, and `a_pony`; integration is overload candidate note formatting, with risk in name-based diagnostic special-casing becoming too broad or too narrow.

## `sources/llvm-project/clang/test/SemaTemplate/elaborated-type-specifier.cpp`
Purpose: exercises elaborated dependent type specifiers (`struct T::X`, `enum T::X`, `template X<int>`) in declarations and canonical equivalence. Key symbols are `PR6915::D`, `DeclOrDef`, `PR6649::foo`, and `canon::t1`-`t4`; integration is declaration parsing plus type canonicalization, with risk in dependent nested-name-specifier rejection and ambiguous overload resolution among elaborated/non-elaborated forms.

## `sources/llvm-project/clang/test/SemaTemplate/enum-argument.cpp`
Purpose: simple positive coverage for enum non-type template parameters, enum-valued constant expressions, and enum use in bit-fields. Key symbols are `C<val>`, `get_size`, `X0`, and `rdar8020920::X`; integration is constant evaluation during instantiation, with low risk beyond enum underlying-value propagation.

## `sources/llvm-project/clang/test/SemaTemplate/enum-bool.cpp`
Purpose: ABI/IR smoke test for scoped enum with underlying type `bool` used as a non-type template parameter. Key symbols are `enum E : bool`, `S<E>::Inner`, and explicit instantiation `S<A>`; integration is `-emit-llvm`, so the study note is that this guards frontend lowering and mangling/constant handling for unusual enum underlying types.

## `sources/llvm-project/clang/test/SemaTemplate/enum-forward.cpp`
Purpose: checks Microsoft-compat mode acceptance of a forward-declared enum type member inside a class template. Key symbol is `X<T>::E *e`; integration depends on `-fms-compatibility`, with risk in dialect-specific acceptance of enum forward references.

## `sources/llvm-project/clang/test/SemaTemplate/equivalence.cpp`
Purpose: verifies that expression profiling / canonicalization for dependent trailing-return types treats post-increment/decrement consistently before and after overload resolution rewrites. Key symbols are `PostIncDec::inc` and `dec`; integration is redeclaration detection, with risk in AST profiling producing distinct signatures for semantically identical dependent expressions.

## `sources/llvm-project/clang/test/SemaTemplate/example-typelist.cpp`
Purpose: positive metaprogramming example for cons-list operations (`length`, `reverse`, `find`) using template specialization and compile-time assertions. Key symbols are `cons`, `nil`, `is_same`, `length`, `reverse`, `find`; integration is basic template instantiation coverage, with study value as a compact reference for pre-C++11 template metaprogramming patterns.

## `sources/llvm-project/clang/test/SemaTemplate/exception-spec-crash.cpp`
Purpose: crash regression for noexcept/defaulted special member interaction when a member has a move constructor with dependent noexcept. Key symbols are `is_nothrow_move_constructible`, `basic_string`, and `Foo`; integration is semantic analysis of defaulted move operations, with risk in exception-spec computation during member-wise generation.

## `sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation-cxx20.cpp`
Purpose: tests explicit instantiation selection among constrained member overloads in C++20, including no viable candidate, ambiguity, and successful subsumption. Key symbols are concepts `C`/`D` and `a<T>::no_candidate/subsumes/ok/ok2/ambiguous`; integration is constraint satisfaction plus partial ordering for explicit instantiation, with risk in picking the wrong constrained overload.

## `sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation-diag-location.cpp`
Purpose: ensures duplicate explicit-instantiation diagnostics point at the prior explicit-instantiation statement, not an earlier implicit use. Key symbols span functions, class templates, variable templates, namespace members, and nested members in `GH21133`; integration is source-location bookkeeping, with study note that this is purely about note attachment quality.

## `sources/llvm-project/clang/test/SemaTemplate/explicit-instantiation.cpp`
Purpose: large coverage file for explicit instantiation syntax, matching, exception-spec matching, undefined static data members, ambiguous references, invalid definitions, and nested-member cases. Key symbols include `X0`, `X2`, `Foo`, `undefined_static_data_member::*`, `PR21942`, and `Qualified::C<int>::D::f`; integration spans parser, overload matching, variable-template handling, and exception-spec comparison, with high risk in edge-case diagnostics and “does not refer” resolution.

## `sources/llvm-project/clang/test/SemaTemplate/explicit-specialization-member.cpp`
Purpose: tests explicit specialization of class-template members, nested members, member templates, static members, and C++17 inline variable/member specializations. Key symbols are `X0<char>::f0/f1`, `PR12331::S<int>::U`, `PR18246::Baz<T>::bar<0>`, and `PR41607::Outer`; integration is specialization legality checking, with risk in distinguishing specialization of unspecialized members from legal specializations of already specialized contexts.

## `sources/llvm-project/clang/test/SemaTemplate/ext-vector-type.cpp`
Purpose: validates template use of Clang `ext_vector_type` attributes, element-type restrictions, zero-length rejection, component access, and specialization/deduction on vector types. Key symbols are `make1`-`make6` and `Deduction::X0`; integration is Clang-specific type construction and partial specialization matching, with ABI relevance around vector type identity and component naming rules.

## `sources/llvm-project/clang/test/SemaTemplate/ext_ms_template_spec.cpp`
Purpose: checks Microsoft-extension acceptance of out-of-enclosing-namespace explicit specializations/partial specializations, including member class and member enum cases. Key symbols are `A::ClassTemplate`, `A::ClassTemplatePartial`, and `A::X<int>::Member*`; integration depends on `-fms-extensions`, with risk in accidentally accepting ISO-invalid forms outside extension mode.

## `sources/llvm-project/clang/test/SemaTemplate/extension-sfinae.cpp`
Purpose: verifies narrowing in `decltype(T{...})` participates in substitution failure rather than hard failure at the call site, with pedantic behavior variation. Key symbols are `cce_narrowing::f` and `short{123456}`; integration is list-initialization semantic checking inside substitution, with risk in emitting diagnostics at the wrong phase.

## `sources/llvm-project/clang/test/SemaTemplate/extern-templates.cpp`
Purpose: covers `extern template` suppression/instantiation behavior for class templates, member functions, nested classes, and static members across MS and non-MS targets. Key symbols are `X0`, `X1`, `Inner::g`, and `static_const_member::A`; integration is explicit-instantiation declaration semantics, with ABI/build relevance because `extern template` controls codegen emission boundaries.

## `sources/llvm-project/clang/test/SemaTemplate/fibonacci.cpp`
Purpose: positive compile-time recursion examples using enums and static const members to compute Fibonacci numbers. Key symbols are `Fibonacci`, `FibonacciEval`, `Fibonacci2`, and `Fibonacci3`; integration is basic constant-expression instantiation, useful as a study reference for recursive template evaluation patterns.

## `sources/llvm-project/clang/test/SemaTemplate/find-unexpanded-packs.cpp`
Purpose: exercises unexpanded parameter-pack detection inside lambdas, local typedefs/aliases, using-decls, local classes, and alias-instantiated expressions. Key symbols are the `PackInside*` families and `HiddenPack`; integration is pack-expansion analysis in local/dependent scopes, with risk in losing pack-ness through aliases or over-reporting on names that already encode an unexpanded pack.

## `sources/llvm-project/clang/test/SemaTemplate/friend-template.cpp`
Purpose: broad coverage of friend template declarations, friend function definitions, redeclarations, invalid friend specializations, dependent nested friends, and access effects. Key symbols are `test1::X`, `test2::X0/X1`, `FriendTemplateDefinition::X`, `PR8649`, `PR12585`, and `rdar12350696`; integration is friend injection plus template redeclaration logic, with risk in scope, access, and partial-specialization legality.

## `sources/llvm-project/clang/test/SemaTemplate/friend.cpp`
Purpose: tests non-template friend semantics, qualified friend matching, inline namespace interactions, and instantiation-time diagnostics for invalid friend redeclarations. Key symbols are `A<T>::B`, `qualified_friend::*`, `qualified_friend_finds_nothing`, `PR37556`, and `GH61851`; integration is friend lookup and redeclaration matching, with risk in qualified lookup against existing namespace/class members.

## `sources/llvm-project/clang/test/SemaTemplate/fun-template-def.cpp`
Purpose: verifies that non-dependent constructs in function templates are checked immediately while dependent ones are deferred, across casts, `new`, `delete`, `typeid`, `offsetof`, `__alignof`, and return-type deduction-like contexts. Key symbols are `f1`, `f2`, `GH138657`, `GH115725`, and `GH138731`; integration is core function-template semantic analysis, with risk in premature instantiation or missed hard errors in non-dependent expressions.

## `sources/llvm-project/clang/test/SemaTemplate/function-decl-nested-type-alias.cpp`
Purpose: crash regression for a substituted alias that turns a declaration into an invalid function declaration rather than a variable declaration. Key symbols are `Type<A>` and `Func<float>`; integration is parser/Sema interaction after alias substitution, with risk in malformed function-type creation.

## `sources/llvm-project/clang/test/SemaTemplate/function-pointer-qualifier.cpp`
Purpose: positive coverage for template parameter deduction across pointer-to-function-pointer cv qualification variants. Key symbols are the four `testparam` overloads and `case0`; integration is template argument deduction for pointer qualifiers, with low risk and no diagnostics expected.

## `sources/llvm-project/clang/test/SemaTemplate/function-template-specialization-noreturn.cpp`
Purpose: verifies that explicit specializations inherit/are checked against `[[noreturn]]` / GNU `noreturn` expectations and get return warnings when violated. Key symbols are `f3<1>` and `PR21942::A<0>::foo`; integration is attribute propagation to specializations, with risk in analysis-based warning enablement.

## `sources/llvm-project/clang/test/SemaTemplate/function-template-specialization.cpp`
Purpose: covers explicit function-template specialization matching, ambiguity, prohibition on partial specialization, and odd class-scope specialization syntax. Key symbols are `f0`, `f1`, `f2`, `PR5833::f0`, `PR8295::f`, and `Foo::Bar`; integration is specialization matching against overload sets, with risk in partial-ordering and signature matching diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/generic-lambda.cpp`
Purpose: positive C++20 test for nested generic lambdas, template parameter capture across nested scopes, concepts in lambda templates, and dependent `noexcept` in lambda bodies. Key symbols are `t1`, disabled `t2`/`t3`, and `GH95735::foo`; integration is local template-depth bookkeeping and lambda exception-spec handling, with risk in depth collisions and dependent-noexcept value dependence.

## `sources/llvm-project/clang/test/SemaTemplate/gh138371.cpp`
Purpose: assertion regression for end-location handling when instantiating a template containing an overloaded call operator inside a macro expansion. Key symbols are `ASSIGN_OR_RETURN`, `Loc::operator()`, and `f<T>`; integration is source-range tracking in instantiated expressions, with low semantic complexity but important crash coverage.

## `sources/llvm-project/clang/test/SemaTemplate/gh176152.cpp`
Purpose: regression for local class static data member diagnostics in function templates, ensuring repeated out-of-class definitions diagnose redefinition cleanly. Key symbols are `test1`, `test2`, and local `struct A { static int B; }`; integration is local-class restrictions plus redeclaration tracking, with risk in templated local entity ownership.

## `sources/llvm-project/clang/test/SemaTemplate/gh183983.cpp`
Purpose: parser stress test for malformed template-template-parameter syntax producing a specific stack of errors rather than crashing. Key symbols are the intentionally broken `template <template <> a>::a <`; integration is pure parser diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/gh57362.cpp`
Purpose: positive C++20 coverage for class-type non-type template parameters used directly as placeholder type syntax. Key symbol is `template <TemplateClass nttp> void func();`; integration is C++20 NTTP parsing and acceptance, with no diagnostics expected.

## `sources/llvm-project/clang/test/SemaTemplate/gh57943.cpp`
Purpose: positive test for constrained friend function declaration inside a class using a nested `requires requires(...)` form. Key symbols are `struct s` and `friend void f(T);`; integration is friend parsing with requires-clause attachment.

## `sources/llvm-project/clang/test/SemaTemplate/gh61159.cpp`
Purpose: positive C++20 regression for explicit specialization of nested class declarations before/after primary definitions, including member templates depending on outer `T`. Key symbols are `X<T>::I`, `X<int>::I`, `Y<int>::I`, and `f<ct>()`; integration is nested explicit specialization order, with risk in attaching specializations to the right owning template.

## `sources/llvm-project/clang/test/SemaTemplate/implicit-instantiation-1.cpp`
Purpose: checks when function templates and member functions are instantiated versus remaining unevaluated in `sizeof`, especially for invalid operand combinations. Key symbols are `X::f/g` and free `add`; integration is implicit instantiation timing, with study note that `sizeof` of a call expression can avoid instantiating the body.

## `sources/llvm-project/clang/test/SemaTemplate/inject-templated-friend-post.cpp`
Purpose: codegen and diagnostic regression for injected friend operator definitions in class templates when declaration/definition order varies and optional explicit instantiation/prototype toggles are present. Key symbols are `Streamer<Foo>` and friend `operator<<`; integration is Itanium mangling/codegen plus redefinition diagnostics, with ABI relevance because FileCheck asserts the emitted symbol.

## `sources/llvm-project/clang/test/SemaTemplate/inject-templated-friend.cpp`
Purpose: simpler predecessor of the reordered friend-injection test, ensuring friend `operator<<` is emitted and redefinitions are caught. Key symbols are `Streamer<Foo>`, inline declaration of `operator<<`, and explicit specialization of `Streamer<Foo>::operator()`; integration is friend injection and codegen emission.

## `sources/llvm-project/clang/test/SemaTemplate/injected-class-name.cpp`
Purpose: covers injected-class-name semantics in templates, including using `X` as its own current instantiation, constructor-name confusion, redeclaration equivalence, and nested conflicting member names. Key symbols are `X<T>`, `X0`, `X1`, `pr6326::A`, and `ConflictingRedecl::Nested`; integration is name lookup/canonicalization, with risk in treating injected names as constructors vs template-ids.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-abbreviated-template.cpp`
Purpose: checks instantiation of abbreviated function templates inside class templates, including constraint failure notes and a regression where no explicit `TemplateTypeParmDecl` exists (`id<void(T)>`). Key symbols are `S<T>::foo1`-`foo4`, `G<T...>::foo1/foo2`, and `g<int>`; integration is placeholder-parameter rewriting plus constraint instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-after-fatal-cxx17.cpp`
Purpose: ensures template-related constructor/deduction-guide instantiation does not continue after frontend has already hit fatal error limit. Key symbols are `A(T&, ...)` and deduction guide `A(const T&, const T&) -> A<T&>`; integration is fatal-error short-circuiting.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-anonymous-union.cpp`
Purpose: positive coverage for template instantiation of anonymous structs/unions, nested anonymous unions, constructors selecting anonymous members, and inherited anonymous-member access. Key symbols are `A`, `B`, `C`, `PR7088::f`, `PR7402::X`, and `PR9188::X1`; integration is record-layout and member injection from anonymous unions.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-array.cpp`
Purpose: positive compile-time size checks for arrays in class templates with fixed and dependent bounds. Key symbols are `IntArray`, `TenElementArray`, and `Array<T, N>`; integration is layout instantiation only.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-attr.cpp`
Purpose: positive/ABI-relevant coverage for aligned and packed attributes instantiated through templates, including nested typedef attributes and zero-length arrays in packed structs. Key symbols are `A<T>`, `A<T>::B::i16`, `test1::A`, and `test2::fastscriptmember`; integration is record layout under attributes.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-c99.cpp`
Purpose: tests template instantiation of C99/GNU initializer extensions: designated initializers, array designators/ranges, and compound literals. Key symbols are `DesigInit0`, `DesigArrayInit0`, `DesigArrayRangeInit0`, and `CompoundLiteral0`; integration is extension diagnostics during instantiation, with risk in C++ mode gating and bound checking.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-call.cpp`
Purpose: exercises unqualified call lookup and ADL timing in templates, distinguishing definitions visible at template definition time from later declarations. Key symbols are `N2::call_f0`, `N3::call_f0`, `N4::call_f0`, and global/namespace `f0`; integration is classic two-phase lookup and ADL behavior, with risk in incorrectly accepting late declarations.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-case.cpp`
Purpose: simple instantiation path proving an expression inside a `case`-containing template function still diagnoses the true underlying template error. Key symbols are `alpha` and `_shexp_match`; integration is function-template instantiation through switch/case flow.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-cast.cpp`
Purpose: broad coverage for C-style, `static_cast`, `dynamic_cast`, `reinterpret_cast`, `const_cast`, functional casts, and implicit derived-to-base conversion in instantiated templates. Key symbols are `CStyleCast0`, `StaticCast0`, `DynamicCast0`, `ReinterpretCast0`, `ConstCast0`, `FunctionalCast1/2`, and `Derived2`; integration is cast semantic checking after substitution.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-clang.cpp`
Purpose: Clang-specific expression instantiation coverage for vector swizzles and `__builtin_shufflevector`. Key symbols are `ExtVectorAccess0/1` and `ShuffleVector0`; integration is frontend builtin checking and vector component semantics, with ABI relevance for vector types.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-complete.cpp`
Purpose: tests contexts that require a complete class-template instantiation: fields, subscripting pointers, pointer arithmetic, `new`, member pointers, base binding, conversions, and dependent inheritance. Key symbols are `X<T>`, `X1/X2/X3`, `PR6376::Y`, `TemporaryObjectCopy::X`, `PR7080::X`, `pr7199::B`, and `PR8425`; integration is completeness triggering logic, with risk in over- or under-instantiating.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-decl-dtor.cpp`
Purpose: ensures template destructor bodies are instantiated when an object is actually created and destroyed. Key symbols are `A<T>::~A` and `a()` creating `A<int>`; integration is delayed destructor instantiation, with risk in missed diagnostics in destructors.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-decl-init.cpp`
Purpose: positive regression set for declaration initialization in templates, including copy/direct initialization, arrays of non-trivial types, and zero-initialization of aggregates. Key symbols are `oldstylemove`, `X1`, `f0`, `f1<2>`, and `PR20346::OpenFileSession`; integration is initialization AST preservation across instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-declref-ice.cpp`
Purpose: positive coverage for static const integral members and out-of-line definitions referenced in templates and array bounds without ICE/assertion failures. Key symbols are `x<i>::j`, `X0<T>::value`, and `X1<T>::value`; integration is constant-expression materialization of template static data.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-declref.cpp`
Purpose: covers nested dependent decl refs, enums, typedefs, local unions, pointer-to-member safe-bool conversion, and ODR-use triggering of function template instantiation. Key symbols are `N::Outer::Inner::InnerTemplate::VeryInner`, `N2::Outer2::Inner`, `smart_ptr`, `test1::f`, and `test2::f`; integration is name lookup within instantiated nested classes, with risk in member vs type resolution.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-deeply.cpp`
Purpose: positive stress test for very deep nested member-template instantiation and one nested member-struct case (`Foo<int>::Bar`). Key symbols are `A::B::C::D::E` and `Foo<T>::Bar`; integration is depth/scoping robustness rather than diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-default-assignment-operator.cpp`
Purpose: ensures implicit/defaulted assignment operators instantiate user-provided member assignment operators in aggregates and derived classes. Key symbols are `RefPtr<T>::operator=`, `PassRefPtr`, `A`, and `B`; integration is special-member synthesis triggering member operator lookup.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-dependent-nested-name.cpp`
Purpose: positive test for dependent nested-name use through a dependent base (`Y<T>::A`) resolving to a typedef. Key symbols are `X<T>::A`, `Y<T>`, and `Z<T>`; integration is dependent nested-name instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-elab-type-specifier.cpp`
Purpose: positive regression for elaborated type specifier selection when a base class has both a nested type and a data member named `foo`. Key symbols are `Base<T>::foo` and `Derived<T>::type`; integration is dependent name classification in elaborated type specifiers.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-enum-2.cpp`
Purpose: positive test for enum constant expressions inside class templates with casts and shifts. Key symbols are `X<IntBits>::IntShift` and `ShiftedIntMask`; integration is constant evaluation on non-type template parameters.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-enum.cpp`
Purpose: positive enum-instantiation coverage for enum-valued computations inside templates and local enums in function templates. Key symbols are `adder`, `PR6375::f`, and `EnumScoping::C`; integration is enum constant propagation and scoping.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-exception-spec-cxx11.cpp`
Purpose: major C++11 noexcept/dynamic-exception-spec instantiation suite covering deferred instantiation, recursive exception specs, ambiguity, virtual override checking, lambdas, and local declarations. Key symbols include `f1`, `A<T>::B<U>::f`, `S<N>::recurse`, `dr1330_example::*`, `core_19754_example::*`, `pr9485::*`, `Derived<T>::f/g`, `PR12763`, `Variadic::*`, and `NondefDecls::f1`; integration is exception-spec instantiation timing, with high risk in recursion and availability queries.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-exception-spec.cpp`
Purpose: pre-C++11 dynamic-exception-spec counterpart, focusing on instantiation of `throw(T)` in function pointer conversions and incomplete-type rejection. Key symbols are `f1` and `f(void (*p)() throw(T))`; integration is exception-spec compatibility checking.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expanded-type-constraint.cpp`
Purpose: tests instantiation of expanded constrained template parameter lists (`same_as<Ts>...`, `either<Ts, Us...>...`) and resulting notes. Key symbols are concepts `same_as`/`either` and `T<Ts...>::foo` / `T::S<Us...>::foo`; integration is pack-expanded type constraints and diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-explicitly-after-fatal.cpp`
Purpose: ensures explicit instantiation declarations/definitions do not trigger crashes or extra work after a fatal parse/type error. Key symbols are `Bar<int>` and the initial `unknown_type` declaration; integration is fatal-error handling.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-1.cpp`
Purpose: broad expression-instantiation suite for bit-fields, unary/binary operators, function-call operators, inline asm, placement new, and dependent constant expressions. Key symbols are `Bitfields*`, `increment`, `add`, `test_call_operator`, `test_asm`, `PR6424::*`, `PR10864`, and `TestAsmCleanup`; integration is expression semantic checking after substitution, with risk in asm operand typing and bit-field constant evaluation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-2.cpp`
Purpose: positive expression-instantiation coverage for overloaded binary/unary operators, `sizeof` of operator results, conditional expressions, dependent member calls, and template argument formation from expression sizes. Key symbols are `N4::BinOpOverload`, `UnaryOpOverload`, `N6::Cond`, `N7::Cond`, `X0::f`, `N8::test_plus`, `N9::B`, `N10::A`, `PR7202::X`, and `N13::A`; integration is operator lookup plus dependent-expression typing.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-3.cpp`
Purpose: tests imaginary literals, overloaded compound assignment, GNU conditional `?:`, statement expressions, `__builtin_choose_expr`, and va_list builtins in templates. Key symbols are `ImaginaryLiteral0`, `PlusEquals0`, `Conditional0`, `StatementExpr0`, `Choose0`, and `VaArg0`-`VaArg3`; integration is GNU/target-specific builtin semantics, with risk around ABI-specific va_list rules.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-4.cpp`
Purpose: large suite for value initialization, temporary construction/destruction, `new`/`delete`, throw expressions, `typeid`, type traits, initializer lists, member references, and member calls. Key symbols are `ValueInit0`, `BuildTemporary0`, `BadX`, `New0`-`New3`, `Delete0`, `Throw1`, `TypeId0/1`, `is_pod`, `InitList1/2`, `DotMemRef0`, `ArrowMemRef0`, `MemberFuncCall0`, and `QualifiedDeclRef0`; integration is expression/type checking across many core AST nodes, with risk in instantiation-order of constructors/destructors and typeid completeness.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-5.cpp`
Purpose: smaller regression set for postfix increment in templates, `__builtin_offsetof` with nested members and anonymous unions, and invalid unary `+` on class members. Key symbols are `x(A)`, `PR5880::A`, `AnonymousUnion`, and `AddrOfClassMember::S`; integration is expression building for builtin-offsetof and member-address contexts.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-6.cpp`
Purpose: codegen-only regression for overload resolution between a templated trailing-return overload and an ellipsis fallback, instantiated twice. Key symbols are `X::g`, `X::f(T) -> decltype(g(t))`, and `X::f(...)`; integration is `-emit-llvm-only`, guarding repeated instantiation/codegen stability.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-expr-basic.cpp`
Purpose: basic positive smoke test that trivial expression node kinds instantiate cleanly inside templates. Key symbols are literals, `__func__`, `nullptr`, and `__null` in `S<T>::f`; integration is broad AST-node coverage.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-field.cpp`
Purpose: checks field instantiation rules for illegal function-type fields, non-integral bit-fields, mutable invalid types, destructor-triggered concept-check style machinery, and undefined nested members. Key symbols are `X<T>`, `PR7123::*`, `PR7355::A<T>::D`, and `PR8712::B`; integration is class layout/member-type validation, with risk in diagnostic timing for nested class instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-friend-class.cpp`
Purpose: positive smoke test that an undeclared friend class template name can be introduced by friendship inside a class template. Key symbols are `X<T>` and `friend class Y;`; integration is friend injection.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-friend-function.cpp`
Purpose: positive regression for friend function template declarations inside class templates, including operator templates and deleted friend definitions. Key symbols are `PR10856::operator-`, `PR10856_Root::g`, and `PR43400::X`; integration is friend injection plus emitted symbol naming, with ABI relevance shown by FileCheck.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-function-1.cpp`
Purpose: extensive statement-level function-body instantiation coverage: invalid arithmetic, pointer/reference issues, returns, loops, switch duplication, gotos, catches, and member references. Key symbols are `X0`-`X7`, `While0`, `Do0`, `For0`, `Member0`, `Switch0/1`, `IndirectGoto0`, `TryCatch0`, `PR7016`, and `PR9880`; integration is core statement/expression checking during template body instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-function-2.cpp`
Purpose: smaller function instantiation set for constructors, local typedefs, `used` attribute instantiation, function-variable templates, alias-tag definitions, and delayed member calls. Key symbols are `S<T>`, `PR7184::f`, `UsedAttr::foo`, `PR9654::f`, `AliasTagDef::f`, and `rdar15464547::B`; integration is body instantiation plus attribute-forced emission.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-function-params.cpp`
Purpose: tests function-type template parameters, pointer-to-function NTTPs, weird parameter-type instantiation, and Boost-like concept-check machinery. Key symbols are the `if_` / `requirement_` network, `instF0`, `FuncPtr`, `PR6990`, and `InstantiateFunctionTypedef::X`; integration is parameter-type substitution and target calling-convention attributes.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-incomplete-typo-suggested-error-limit.cpp`
Purpose: regression for typo correction to an incomplete type (`String` -> `string`) under `-ferror-limit=1`, ensuring no assertion after the primary diagnostic. Key symbols are `single<SetKeyType>` and typoed `String`; integration is typo correction + error-limit behavior.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-init.cpp`
Purpose: broad initialization-instantiation suite covering direct/copy construction, inherited constructors, static member initializers, array length deduction, default member initializers, list-init, returned temporaries, and inherited constructors with `initializer_list`. Key symbols are `f0`, `f1`, `PR6457::B`, `PR10001::S`, `PR7985::Description`, `PR13064::B/C`, `PR16903::fun`, `ReturnStmtIsInitialization::f`, `InitListUpdate::f`, and `RebuildStdInitList::f`; integration is initialization semantics across many forms, with risk in rebuilding original init syntax after substitution.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-invalid.cpp`
Purpose: malformed parser/instantiation crash test built from heavily reduced invalid code. There are no meaningful semantic symbols to reuse; the integration role is purely “don’t crash while parsing/instantiating nonsense.”

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-local-class.cpp`
Purpose: covers local classes inside function templates, including member functions, virtual functions, lambdas, default arguments/noexcept, forward declarations of local tags, and several regressions on captures and conversions. Key symbols include `f0`, `PR5764::X::Bar`, `local_class_with_virtual_functions::f`, `TemplatePacksAndLambdas::S::f`, `PR17740::C::func`, `PR18653::*`, `PR21332::*`, and `LambdaInDefaultMemberInitializer`; integration is local-entity instantiation and closure type handling, with risk in scope ownership and deferred lambda instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-class.cpp`
Purpose: tests nested member-class instantiation, injected-class-name confusion, explicit out-of-line member-class definitions, alias-tag definitions, and dependent nested member errors. Key symbols are `PR8965::Y::Inner`, global `X<T>::C/D/E/F`, `test1::Registry`, `test2::A/B/C`, and `rdar10397846::A<N>::B::C`; integration is nested-class ownership and delayed member completion.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-expr.cpp`
Purpose: covers template instantiation of member expressions including dependent base ambiguity, member calls through qualified template-ids, and invalid non-static data member references. Key symbols are `ExprEngine::registerCheck`, `test1::B`, `test2::B`, and `PR14124::*`; integration is member lookup and base-class selection during instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-initializers.cpp`
Purpose: checks member-initializer instantiation for bad conversions, reorder warnings, base-class constructor calls, value-init of members, and array member initialization. Key symbols are `A<T>::A()`, `B<T>::B()`, `BB<T>`, `Y<T>`, and `Array<T>`; integration is ctor initializer-list semantic replay.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-pointers.cpp`
Purpose: tests pointer-to-member types and expressions in templates, including invalid member-pointer formation, NTTP member pointers, value-dependent member pointer instantiation, and constant-expression limits with anonymous members. Key symbols are `X1`, `X2`, `X3`, `X4`, `ValueDepMemberPointer::S`, and `PR18192::A`; integration is member-pointer typing and constant expression rules.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-specialization.cpp`
Purpose: positive C++20 regression for explicit specialization of a member function template inside a class template when a generic lambda exists at the same template depth. Key symbols are `FunctionTemplate::S::foo<1>` and the returned lambda; integration is template-depth bookkeeping for specializations.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-template.cpp`
Purpose: broad coverage for member templates, nested class templates, dependent return types, invalid references/void uses, non-type template parameters of dependent type, and several older regressions. Key symbols are `X0::f0/f1`, `X1::Inner0`-`Inner4`, `X2`, `N0::X1`, `PR6239`, `PR7587`, `PR7669`, `PR8489`, and `rdar8986308`; integration is member-template instantiation and nested template argument substitution, with risk in out-of-line nested definitions and dependent NTTP legality.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-method.cpp`
Purpose: tests member function and static member declaration instantiation, overloaded methods collapsing after substitution, abstract destructors, conversions, dependent base member calls, and invalid in-class specializations. Key symbols are `X<T>`, `Overloading<T,U>`, `HasDestructor`, `Constructors`, `ConvertsTo`, `X0Base`/`X1`/`X2`/`X3`, `SameSignatureAfterInstantiation::S`, and `PR22040`; integration is method signature formation and class-member redeclaration logic.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-non-dependent-types.cpp`
Purpose: ensures non-dependent types/names in templates are handled consistently at instantiation, including destructor syntax on non-class template arguments and pre-C++17 instantiation of referenced members. Key symbols are `X1<int>::member`, `instantiate<&X1<int>::member>`, and `C<Q, A>::f`; integration is non-dependent semantic checking plus destructor-name lookup.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-non-type-template-parameter.cpp`
Purpose: positive coverage for ordinary NTTP deduction/use, pointer-to-member NTTPs with cv mismatch, and default enum NTTP propagation through inheritance/copy constructors. Key symbols are `StringSwitch::Case`, `member<test_class,const int,&...>`, and `rdar8980215::X0/X1`; integration is NTTP binding and template copy construction.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-overload-candidates.cpp`
Purpose: checks that overload resolution only instantiates the chosen candidate, but that chosen candidates with dependent return types or complete-type requirements are still instantiated. Key symbols are overload set `f`, `S_ : S<T>`, `X<void>::f`, and `PR13098::B`; integration is overload-resolution/instantiation boundary, with risk in over-instantiating rejected candidates.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-overloaded-arrow.cpp`
Purpose: positive regression for repeated use of overloaded `operator->` inside a template. Key symbols are `Iter::operator->` and `Foo<T>`; integration is member-access expression rewriting.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-partial-spec.cpp`
Purpose: positive C++14 coverage for nested class-template partial specialization and variable-template partial specialization inside a class template. Key symbols are `A<T>::B<U*>`, `B<T>::var1<U*>`, and `B<T>::var2<U*>`; integration is partial-specialization attachment for members.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-pure-virtual-function.cpp`
Purpose: checks warnings for instantiating undefined pure/non-pure virtual template members when bodies or vtables require them. Key symbols are `GH74016::B/D`, `call_pure_virtual_function_from_virtual::B/D`, and `non_pure_virtual_function::B/D`; integration is undefined function-template warning machinery tied to virtual dispatch/vtable use.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-requires-clause.cpp`
Purpose: exercises instantiation of requires-clauses using type packs, value packs, both clause positions, and dependent member expressions like `this` and invalid `U::foo`. Key symbols are `f1`, `f2`, `f3`, `S::f`, `S1::f`, `S2::f`, `S3::f`, and `S4::foo/goo`; integration is constraint substitution and note generation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-requires-expr.cpp`
Purpose: large diagnostic-focused suite for instantiated requires-expressions: local parameters, packs, type requirements, simple/compound requirements, return-type requirements, nested requirements, and several regressions. Key symbols are `false_v<requires ...>` helpers plus namespaces `type_requirement`, `expr_requirement`, `nested_requirement`, `GH84020`, `GH110785`, `GH184562`, and `SusbtitutionFailureInArguments1`; integration is raw instantiated-printing of requires-expressions, with risk in substitution-failure reporting and sugared type preservation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-scope.cpp`
Purpose: tests whether definitions written with substituted alias arguments (`X<A<T, decltype(...)>...>`) are treated as members of the primary template or rejected, and how substitution failure behaves at use sites. Key symbols are `X<T...>::f/n`, alias `A`, and `g()`; integration is scope matching for out-of-class member definitions, with risk in treating substitution failure as SFINAE where it is not.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-self.cpp`
Purpose: regression suite for self-recursive instantiation cycles in classes, constexpr functions, default arguments, default member initializers, nested enum definitions, exception specs, variables, and template defaults. Key symbols are `test1::A::B`, `test4::A::B`, `test5::A::f/g`, `test8::A::n`, `test10::A::f`, `test11::var/X/Y`, `test12::f`, `test13::A::*`, and `test15::variant`; integration is recursion detection, with high risk in stack overflows and poor cycle diagnostics.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-sizeof.cpp`
Purpose: verifies instantiation behavior inside `sizeof`, including VLA notes and unevaluated references to non-static data members in dependent contexts. Key symbols are `f(T n)`, `M<T>::m`, `M<T>::f`, and `bar<T>::foo::array`; integration is unevaluated-context handling, with risk in building the wrong kind of expr for member references without `this`.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-static-local.cpp`
Purpose: regression for static locals used as references in deduced return types through `decltype`, ensuring no crash on lifetime/instantiation edge cases. Key symbols are `A<int &>`, `S()`, and disabled `T()` case; integration is static-local ownership with template instantiation.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-static-var.cpp`
Purpose: covers static data member initialization in class templates, out-of-line definitions, constant-expression failures, `typeid`/destructor-triggered instantiation, array-bound references to string static members, and specialization differences. Key symbols are `X<T,Divisor>::value`, `Y<float>`, `Z<T>::value`, `Y1`, `Y2`, `StaticVarWithTypedefString`, and `ArrayBound::Foo/Bar`; integration is static storage member instantiation and constant evaluation, with risk in late array-bound mismatches and target-specific `constexpr` rules.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-subscript.cpp`
Purpose: tests subscript operator resolution in templates, including overloaded `operator[]`, implicit conversions for indices, and a simple boolean-result regression. Key symbols are `Sub0`, `Sub1`, `ConvertibleToInt`, `Subscript0`, and `S<int>::operator[]`; integration is overload resolution for `[]`, including C++23 mode coverage.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-template-argument.cpp`
Purpose: checks constraint normalization/subsumption and ambiguity when concept arguments involve NTTP expressions and `decltype(T)`-style dependent types, including pack cases. Key symbols are concepts `C1`/`C2` and the several `foo` overload sets in global, `case1`, `packs`, `case2`, and `case3`; integration is constraint comparison after template argument substitution, with risk in candidate subsumption ordering.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-template-template-parm.cpp`
Purpose: covers template-template parameter matching, dependent template template parameters with value-type parameters, and dependent nested template template member extraction. Key symbols are `apply`, `add_pointer`, `add_reference`, `X0`, `X1`, `X2`, `Comp`, and `PR8629::X1::Inner::VeryInner`; integration is template template parameter compatibility and nested dependent template lookup, with risk in type mismatch notes for value-parameter kinds.

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-try-catch.cpp`
Purpose: tests catch-parameter legality in instantiated templates, especially rvalue-reference catches and inaccessible copy constructors for caught objects. Key symbols are `TryCatch0<T>::f` and `PR10232::Templated<T>::Exception`; integration is exception object semantics during catch-clause instantiation.
