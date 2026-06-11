## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/example-bind.cpp`
Purpose: syntax-only C++11 example implementation of `bind` from N2080, used to stress variadic tuple plumbing plus binder dispatch. Key symbols are the homegrown traits (`add_reference`, `add_const_reference`, `enable_if`, `is_placeholder`, `is_bind_expression`), recursive `tuple`, index generation via `int_tuple` / `make_indexes`, and binder pipeline `bound_functor` -> `apply_functor` -> `mu`; it integrates as a positive Sema test, but study note: `mu(reference_wrapper<T>&, ...)` calls `bound_arg.get()` even though `reference_wrapper` only exposes conversion-to-`T&`, so that path is latent / uninstantiated in this file.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/example-function.cpp`
Purpose: minimal `std::function`-style variadic wrapper from N2080, validating function-type partial specialization and parameter-pack forwarding. Important symbols are `invoker_base<R, Args...>`, `functor_invoker<F, R, Args...>`, and `function<R(Args...)>` with raw-pointer cloning / swapping; dependencies are only local templates and ordinary callable conversions, and the main risk is semantic incompleteness rather than parser issues: null `invoker` on default construction, no move support, and unchecked `operator()`.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/example-tuple.cpp`
Purpose: standalone tuple example from N2080, covering recursive variadic inheritance, creation helpers, trait helpers, `get`, and relational operators. Important symbols are `tuple<Head, Tail...>`, `make_tuple`, `tie`, `tuple_size`, `tuple_element`, and `get_impl`; integration role is a positive compile-only conformance sample, with risks around being intentionally minimal: no bounds checking, recursive copy semantics, and only the exercised reference-wrapper cases are trustworthy.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/ext-blocks.cpp`
Purpose: verifies Clang Blocks support when parameter packs appear in block bodies, block parameter lists, and block invocations under `-fblocks`. `f0` / `f1` / `f2` / `f3` test legal pack use, while `PR9953` deliberately leaves `block_args` unexpanded to check the diagnostic; integration is directly in Clang’s parser/Sema interaction for the Blocks extension.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/fixed-expansion.cpp`
Purpose: exercises expanding packs into fixed-arity templates, defaulted template arguments, deduction through defaults, and invalid alias-template / partial-specialization forms. Important namespaces are `ExpandIntoFixed`, `ExpandIntoFixedShifted`, `Deduction`, `PartialSpecialization`, `FixedAliasTemplate`, and `PR18401`; risks are mostly diagnostic correctness and edge-case matching where a pack is expanded into non-pack positions or a specialization is never more specialized than its primary.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/init-capture.cpp`
Purpose: C++20/C++2a coverage for lambda init-capture packs, both valid pack captures and invalid uses outside their expansion scope. The core symbols are pack init-captures `[..., xs = args]`, ` [&...x = t]`, variable templates `x` / `y`, and failing `static_assert`s; integration is into lambda parsing, scope management, pack-expansion rules, and constexpr evaluation, with the main study point being that capture packs are only expandable where the language explicitly permits it.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/injected-class-name.cpp`
Purpose: checks that out-of-line declarations/definitions involving variadic templates compute the injected-class-name correctly. `X0` primary/specialized templates, nested `Inner`, and `rdar8848837::X` / `X1` cover return types and current-instantiation rebuilding for function-type partial specializations; the file is pure positive coverage for name matching and dependent spelling.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/metafunctions.cpp`
Purpose: a grab-bag of common variadic metaprogramming patterns used as Sema coverage. Important pieces are counting packs, transforming template-template arguments, arithmetic over `int...`, recursive summation, index construction, template-template application, function-type arity extraction, and recursive replacement in nested templates; risks are concentrated in the few intentional warning/error checks (`R(Types......)`, undefined `Arity` instantiation), while most of the file is positive metaprogramming smoke coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/multi-level-substitution.cpp`
Purpose: stresses substitution when packs are matched across multiple template nesting levels, including type packs, non-type packs, function types, and template-template packs. Key symbols are the many `Inner` partial specializations in `PacksAtDifferentLevels`, plus regression cases `PR13811`, `ExpandingNonTypeTemplateParameters`, `ExpandingFunctionParameters`, `PR10230`, and `PR13386`; this integrates deeply with substitution and pack-length checking, and risks are mostly intentional failures proving the compiler rejects mismatched pack arities and bad constant expressions.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/p1.cpp`
Purpose: minimal sanity test that distinct variadic class template specializations are different types. The only real symbol is `Tuple<...>` with several pointer declarations; the bad initialization from `Tuple<int, char>*` to `Tuple<int, float>*` is the core negative check.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/p2.cpp`
Purpose: basic variadic function-template calls plus a recursive variadic function with no zero-argument base case. `f(Types... args)` validates ordinary calls, while `recurse_until_fail` intentionally recurses to an empty pack and checks the instantiation-note chain; study note: this is about diagnostic quality as much as correctness.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/p4.cpp`
Purpose: broad conformance file for legal pack-expansion contexts from [temp.variadic] and related clauses, across parameter lists, initializer lists, base lists, mem-initializers, template arguments, exception specs, and lambdas. Important anchors are `PR11850`, `HasMixins`, `tuple_of_refs`, `tuple_of_ints`, and `PackExpansionWithinLambda`; integration is wide Sema coverage, with risks centered on mode-specific diagnostics (`pre20` vs `post20`) and many intentionally failing subcases.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/p5.cpp`
Purpose: exhaustive negative corpus for unexpanded parameter packs, illegal expansions, and pack-length mismatch diagnostics across types, expressions, declarations, specializations, and overload sets. Symbols like `Expansion`, `TestPPName`, `TestUnexpandedDecls`, `WorkingPaperExample::zip`, `PR16303`, `PR21289`, `PR26017`, and `GH58452` cover many AST forms; integration role is regression protection for pack-detection logic, and the main study note is that this file is diagnostic-focused rather than semantic-library-like.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/parameter-matching.cpp`
Purpose: verifies template parameter pack redeclarations must match prior kind/pack-ness, and that out-of-line definitions reuse the same parameter-pack structure. The `X1t` / `X2t` families cover type, non-type, and template-template pack conflicts; `rdar8859985::X<T>::X(...)` checks matching for nested out-of-line constructor definitions.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/partial-ordering.cpp`
Purpose: positive tests for partial ordering of class partial specializations and function templates involving packs. `X1<tuple<...>>` specializations differentiate ordinary, ref-pack, and head-ref forms, while `f0` / `f1` / `f2` show overload resolution against variadic vs fixed/ellipsis alternatives; integration is overload ranking and specialization ordering.

## `sources/llvm-project/clang/test/CXX/temp/temp.decls/temp.variadic/sizeofpack.cpp`
Purpose: positive coverage for `sizeof...` appearing in array bounds, return types, aliases, SFINAE, and C++20 requires expressions. Important symbols include `make_array1`, `make_array`, `X::get_t`, `cxx_throw`, `mkcoords`, and `GH81436::func`; risks are low because this is almost entirely compile-only success coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.deduct.guide/p1.cpp`
Purpose: grammar and semantic restrictions for deduction-guide declarations in C++17, including valid guide syntax and many invalid declarator / storage / definition forms. The file’s value is in its matrix of errors: invalid return-type spelling, missing trailing return type, forbidden `friend`/`typedef`/`constexpr`/`inline`/`static`, and illegal explicit instantiation/specialization; integration is parser recovery and Sema rule enforcement.

## `sources/llvm-project/clang/test/CXX/temp/temp.deduct.guide/p2.cpp`
Purpose: positive CTAD example modeled on the standard, where `S(U) -> S<typename U::type>` guides `S x{A()};`. Key dependency is `A::type` plus an implicit conversion operator; study note: this is very small but important as a “normal” deduction-guide success case next to the mostly negative guide tests.

## `sources/llvm-project/clang/test/CXX/temp/temp.deduct.guide/p3.cpp`
Purpose: tests deduction-guide redeclarations, overloading, alias-template rejection, wrong-scope declarations, and guide target validation. Important symbols are the multiple `A(...) -> A<...>` guides and `WrongScope` namespace cases; risks are subtle scope rules and the distinction between return-type-based overloading that is okay via SFINAE versus outright redeclaration or “not a class template” errors.

## `sources/llvm-project/clang/test/CXX/temp/temp.deduct/p5.cpp`
Purpose: code-completion regression for abbreviated function templates / constrained placeholders. `void bar(C auto foo); int y = bar(` is not about runtime behavior; it exists so parsing and completion at the call site remain stable and diagnostic-free.

## `sources/llvm-project/clang/test/CXX/temp/temp.deduct/p7.cpp`
Purpose: regression for deduction and instantiation of exception specifications during overload handling. The overloaded `f` templates differ only in pointer-vs-nonpointer plus `noexcept(T::x)` vs `noexcept(T::y)`, and the explicit specialization `f<A>(A, int*)` forces the bad `T::y` path to be instantiated; study note: the risk here is timing of exception-spec substitution.

## `sources/llvm-project/clang/test/CXX/temp/temp.deduct/p9.cpp`
Purpose: C++20 test for immediate context rules around lambda expressions during template argument deduction. `f`, `g`, `h`, and `i` show that substitution failures inside lambdas are hard errors rather than ordinary SFINAE here, while `j` shows the contrasting case where the lambda itself is formed successfully and only the call expression fails in immediate context, selecting the fallback overload.

## `sources/llvm-project/clang/test/CXX/temp/temp.explicit/p8.cpp`
Purpose: ensures explicit specializations of constrained function templates only match a viable constrained primary template. The primary `f` has both template and function `requires` clauses; attempted specializations for `int`, `char/short`, and `char[100]` are all rejected because no corresponding primary-template specialization survives constraints.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.arg.explicit/p1.cpp`
Purpose: positive acceptance of explicit template argument specification for simple function templates returning references or class-template instances. `make<int&>()`, `make<A<int>>()`, and `make2<A<int>>()` are the central study points; this is mostly parser / deduction smoke coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.arg.explicit/p3-0x.cpp`
Purpose: C++11 explicit template arguments combined with packs and defaults in function templates. `ParameterPacksWithFunctions::f` returns `unsigned_c<count<Types...>::value>`, while `rdar12176336::method::getImplementation` uses a variadic signature pack plus a default function-pointer alias; the file is positive regression coverage for explicit-arg pack plumbing.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.arg.explicit/p3-nodeduct.cpp`
Purpose: checks template-ids naming functions in non-deduced contexts such as passing function pointers, NTTPs, and `__typeof__`. `Call(f<int>)`, `Constant<void(int), &f<int>>`, and `__typeof__(f<int>)` are positive; the overloaded `g<float>` case intentionally fails because the template-id does not resolve to a unique function.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.arg.explicit/p3.cpp`
Purpose: classic explicit template-argument behavior where some parameters are supplied and the rest deduced, plus function-template names used as function pointers. Important regressions are `PR5910`, `PR5949`, and `PR7641`; risks are mainly cross-language-mode warnings for string literal to `char*` conversion and overload resolution when only part of the template-id is explicit.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.arg.explicit/p9-0x.cpp`
Purpose: verifies that explicitly specified template arguments can seed a parameter pack and deduction can extend it. `first_arg`, `second_arg`, `accept_tuple`, and `accept_function_ptr` cover value packs, tuple packs, and function-parameter packs; study note: the interesting behavior is that the explicit prefix does not freeze the whole pack length.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/cwg1170.cpp`
Purpose: CWG1170 / access-control-as-SFINAE regression. `has_copy_constructor<T>` uses a `sizeof(U(t))` probe so deleted or inaccessible copy constructors become substitution failures rather than hard errors; integration depends on `__has_feature(cxx_access_control_sfinae)` and the risk area is access/deleted-function handling in deduction.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/p7.cpp`
Purpose: verifies substitution happens inside template parameter declarations themselves, even when the corresponding pack is empty, and that substitution order is lexical. `a`, `b`, and `c` probe dependent parameter declarations; the C++20 reversed-operator-substitution case and `GH53609` cover more exotic pack/substitution ordering bugs.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/p9.cpp`
Purpose: non-type template argument deduction and overload ambiguity with differing NTTP types. The top-level `f<1>` / `f<1000>` cases distinguish `int` vs `signed char` template parameters by language mode, while `PR6707::f2` shows that equal numeric values of different deduced types do not unify.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/sfinae-1.cpp`
Purpose: basic positive SFINAE coverage. `is_class` uses pointer-to-member detection, and `instantiation_order1::f` ensures `enable_if<sizeof(T)==17>` blocks instantiation before `it_is_a_trap<T>::type` is looked up; the key study note is substitution short-circuiting order.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/basic.cpp`
Purpose: baseline call-deduction rules for pointers, cv-qualification, and failed deduction through conversions. `f0`, `f1`, and `f2` plus `test3::func` show that deduction compares parameter/argument types directly and ignores user-defined conversions when forming template arguments.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/p1-0x.cpp`
Purpose: C++11 pack-aware call deduction, including empty packs, reference packs, paired packs, and a non-trailing parameter pack. Key symbols are `get_nth_type`, `first_arg[_ref]`, `second_arg[_ref]`, `first_arg_pair`, and `pack_not_at_end`; the main risk area is the rule that non-trailing packs are not deduced unless explicitly fixed.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/p2.cpp`
Purpose: positive bullet-by-bullet call deduction from arrays, functions, and prvalues. `f0` checks array/function adjustment, `f1` checks deduction from a const class prvalue; this file is straightforward success coverage with no negative branches.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/p3-0x.cpp`
Purpose: forwarding-reference deduction rules and their interaction with class template constructors / deduction guides. `f0(T&&)` and `f1(const T&&)` contrast lvalue/rvalue behavior, while `ClassTemplateParamNotForwardingRef` and `std_example::A` show that a constructor parameter `T&&` inside a class template is not automatically a forwarding reference for CTAD; risk is subtle language-lawyer behavior gated on standard mode.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/p3.cpp`
Purpose: broad test of type adjustments in call deduction: ignoring top-level cv, reference stripping, array bounds, const-ref behavior, pointer qualification conversions, derived-to-base template-id matching, and several regression namespaces. Important cases include `f3`, `f4a/b/c`, `noreturn_stripping`, `PR8462`, `PR9233`, `PR27155`, and `PR28195`; the file’s integration role is to pin many independent deduction rules in one place.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/p4.cpp`
Purpose: tests deduction involving member pointers and function `noexcept` conversions. `PR8598` and `PR12132` cover pointer-to-member type matching, while `noexcept_conversion` checks special function-pointer/member-pointer conversion rules in C++17 and notes the reference case as a likely defect area.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.call/p6.cpp`
Purpose: deduction from overloaded function names passed to function-pointer/reference parameters. `apply` shows cases where the first argument fixes `T` and overload resolution then selects a matching function, while `invoke` shows when an overload set becomes an undeduced context; regressions `rdar8360106` and `PR11713` extend this to reference-qualified function-pointer parameters and overloaded templates.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.conv/p2.cpp`
Purpose: positive deduction through a conversion function template returning `T* const`. `ConvertibleToCVQuals` verifies top-level cv on the conversion result does not block deduction for `int*` and `const int*`; this is a very narrow regression test.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.conv/p3.cpp`
Purpose: positive coverage for conversion-function-template deduction with cv/ref adjustments. `AnyPtr` and `AnyRef` show that deduction ignores top-level cv and uses referred-to types for references; the file exists mainly to validate the happy-path interpretation of [temp.deduct.conv].

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.conv/p4.cpp`
Purpose: deeper conversion-function-template deduction, especially where qualification conversions and reference adjustments matter. `AnyThreeLevelPtr`, `AnyPtrMem`, `TwoLevelPtrMem`, and `non_ptr_ref_cv_qual` intentionally inspect the deduced `T` via assignments that fail when `T` is over-qualified; study note: several `FIXME` comments document known or suspected mismatches between Clang and the standard.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.conv/p5.cpp`
Purpose: C++17 `noexcept`-aware conversion-function-template deduction for function pointers, member function pointers, and references. `A`..`F` distinguish `noexcept(false)` vs `noexcept(true)` conversions; `G` is a regression showing deduction around defaults and inheritance is rejected, but for a documented non-ideal reason.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.funcaddr/p1.cpp`
Purpose: positive deduction of function template addresses. `f0` and overloaded `f1` are assigned to function pointers with and without `&` and extra parentheses; the integration role is function-address deduction / overload resolution rather than template instantiation complexity.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.partial/p11.cpp`
Purpose: function-template partial ordering with explicit template arguments and defaulted function parameters. `f`, `f2`, and `f3` plus `PR9006::X::f` show how more specialized overloads win or become ambiguous; the most useful study note is that a defaulted parameter can materially affect which template is considered more specialized.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.partial/p12.cpp`
Purpose: proves partial ordering for packs is independent of how many arguments end up deduced for those packs. `g` and `h` rank tuple/function overloads with ref-pack specializations, and `test_j::map` shows an explicit instantiation can still target an undefined selected template; integration is overload ranking, not runtime behavior.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.partial/p3.cpp`
Purpose: constexpr partial-ordering regressions with explicit vs deduced arguments and `noexcept`-dependent signatures. `ExplicitArgs::f/g` and `DeducedArgs::f` plus explicit specializations ensure the best match is still selected under constant evaluation; the file is all positive `static_assert` coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.partial/p9-0x.cpp`
Purpose: tiny C++11 regression for core issue 1164. Overloads `f0(T&)` and `f0(T&&)` confirm lvalues choose the lvalue-reference template and rvalues choose the rvalue-reference template.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p1.cpp`
Purpose: negative deduction case where cv-qualification mismatch makes a template-id incompatible. `f(X<const T>)` cannot accept `X<volatile int>`; this is a focused diagnostic test for type compatibility.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p10-0x.cpp`
Purpose: positive test that an explicit specialization of a forwarding-reference template can have function type `void(int&)` and its address matches `void (*)(int&)`. The file is tiny but pins an important function-type identity rule.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p17.cpp`
Purpose: NTTP deduction through class-template arguments and array bounds. `f(A<s>)` and `h(int(&)[s])` show when deduction fails because the deduced non-type parameter type is too narrow or substitution fails, while explicit `<5>` works; study note: cv-qualification on NTTP type (`const short`) is ignored in `g`.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p2-0x.cpp`
Purpose: positive specialization-based equality test for tuples with packs. `same_tuple<tuple<Types1...>, tuple<Types1...>>` confirms pack-wise identity and mismatch behavior; this is small metaprogramming sanity coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p21.cpp`
Purpose: positive deduction and partial specialization involving parameter packs in function and class types. `X<R(int, ArgTypes...)>`, `Y<T, Types&...>`, and `f(void (*)(Types...))` are the core symbols; integration role is to prove zero-or-more argument deduction for each pack in type patterns.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p22.cpp`
Purpose: overload resolution when a parameter pack in one candidate corresponds to a non-pack in another. The three overloads of `f` ensure `f()` selects the pure-pack version, `f(1,2,3)` the head-plus-pack version, and `f(1,2)` the fixed two-parameter version.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p5-0x.cpp`
Purpose: non-deduced contexts involving packs, especially non-trailing parameter packs and initializer-list arguments. `has_nondeduced_pack_test`, `has_non_trailing_pack[_and_more]`, and `VariadicVsInitList::{f,g}` are the main symbols; the risk/study point is that Clang intentionally treats the pack’s arity as deducible in some initializer-list cases while leaving contents non-deduced.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p8-0x.cpp`
Purpose: positive partial-specialization matching for ref-qualified and cv-qualified member function pointer types. `member_pointer_kind` enumerates six forms and validates them with `static_assert`s; this is focused type-pattern coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.fct.spec/temp.deduct/temp.deduct.type/p9-0x.cpp`
Purpose: tests pack expansions not at the end of a template argument list, and the difference between function-parameter vs template-argument nondeduced contexts. `UselessPartialSpec` and `PackExpansionNotAtEndFunctionVersusTemplate` are the core negative cases, while `split_arrays` and `DeduceWithDefaultArgs` cover valid deduction of element types / bounds and defaulted template args; study note: the file documents several places where the wording is awkward or `FIXME`d.

## `sources/llvm-project/clang/test/CXX/temp/temp.names/p2.cpp`
Purpose: regression for access control and early template-name lookup. `PR7163::C::f` passes a private static member template `g<int>` to `h`, checking that the context of lookup is preserved even though the compiler must first determine the name is a template.

## `sources/llvm-project/clang/test/CXX/temp/temp.names/p3-0x.cpp`
Purpose: parser coverage for nested `>` / `>>` in template-ids under C++11 tokenization rules. The valid and invalid `X<...>` / `Y<X<...>>` forms plus `decltype(a < b)` distinguish template-close parsing from shift/comparison parsing.

## `sources/llvm-project/clang/test/CXX/temp/temp.names/p4.cpp`
Purpose: positive dependent-template disambiguation test. `typename T::template apply<U>::type` in `f` validates the required `template` keyword in a dependent nested-name specifier.

## `sources/llvm-project/clang/test/CXX/temp/temp.names/p5.cpp`
Purpose: large negative corpus proving `template` cannot appear after a declarative qualified-id in out-of-line declarations, specializations, definitions, static data members, and enums. Important symbols are nested `A<T>::B<U>::...` members and the final `F` friend cases; integration role is diagnostic enforcement, and the file openly notes some remaining FIXME gaps for friend declarations.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p1.cpp`
Purpose: basic [temp.param] error coverage. It rejects an empty `template<> class` template-template parameter and a primary class template with a defaulted parameter followed by a non-defaulted one; the main integration point is template-parameter-list validation.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p10-0x.cpp`
Purpose: positive C++11 alias-template redeclaration rules with default template arguments. `B2`, `B2t`, and `B2n` mirror type, template-template, and non-type parameter cases; this is syntax/Sema acceptance coverage.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p10-2a.cpp`
Purpose: C++20 constrained alias-template diagnostics. Concepts `C1`..`C4`, `Same`, and `OneOf` are applied to ordinary type parameters, packs, and `auto` NTTPs to verify constraint failure notes; the main risk area is diagnostics quality, with one explicitly unsupported constrained `auto &` case at the end.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p10.cpp`
Purpose: positive pre-C++11-style class template redeclarations with defaults on type, template-template, and non-type parameters. It is the class-template analogue of the alias-template test above.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p11-0x.cpp`
Purpose: C++11 rule matrix for default template arguments and “pack must be last” constraints on primary class and alias templates. `X3*` / `A3*` reject missing defaults after a defaulted parameter, `X2*` / `A2*` show defaulted-before-pack is okay, and `X0*` / `A0*` reject non-final packs; study note: the file also contrasts this with partial specializations and function templates, where deduction changes the rules.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p11.cpp`
Purpose: older-language negative tests for missing defaults after a defaulted parameter. `B1`, `B1t`, and `B1n` cover type, template-template, and non-type parameters with identical structure.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p12.cpp`
Purpose: redeclaration and validation of default template arguments. `B3`, `B3t`, and `B3n` show that repeating the same parameter list without defaults is fine, but reintroducing a default later is an error; `C1` checks that a default template-template argument must itself match the expected parameter shape.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p13.cpp`
Purpose: positive scope rules for template parameters. `template<class T, T* p, class U = T>` demonstrates later parameters/defaults can depend on earlier ones, and the nested template-template example exists to ensure no bogus shadowing diagnostics are produced.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p15-cxx0x.cpp`
Purpose: C++11 parsing of nested `>>` plus advanced parameter-pack-expansion behavior inside template parameter lists. The `ParameterPackExpansions` namespace is the core: it expands packs into template parameter packs, builds `take` / `drop` over synthesized placeholder packs, checks default-argument pack handling, and contains documented FIXME / desired-error cases; the file integrates parser behavior with highly nontrivial template-parameter semantics.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p15.cpp`
Purpose: C++98 counterpart to the right-angle-bracket parsing rules. It requires spaces between adjacent `>` tokens in nested template-ids and warns that `Y<1 >> 2>` changes meaning in C++11.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p2.cpp`
Purpose: syntax and semantic rules for template parameter declarations. It covers `class` vs `typename`, dependent `typename T::type` NTTPs, malformed parameter syntax, invalid storage / function specifiers on non-type parameters, `auto` NTTP in C++17, and the ambiguity where `class X1 *xptr` is correctly parsed as a non-type parameter because `X1` is an existing class.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p3.cpp`
Purpose: scope/name-lookup behavior of template parameters. `X0` and `X1` use type and template-template parameters normally, while `X2` shows that template parameters named `T` and `i` shadow a global class and variable of the same names; `PR6831` broadens that to namespace lookup and template-parameter naming collisions.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p4.cpp`
Purpose: accepted categories for non-type template parameters in the pre-C++20 model. It covers integral, enum, reference, pointer, function pointer, member pointer, and dependent-type NTTPs, and rejects `float`; integration is simple parameter-type validation.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p5.cpp`
Purpose: C++14 regression for decltype and value category of const NTTPs inside class templates. In both `S<I>` and `U<T,v>`, `decltype(I)` / `decltype(v)` reflect the template parameter type, but binding `int&& r = I/v` fails because the NTTP names a temporary-like const object in that context.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p7.cpp`
Purpose: non-type template parameter type rules across language modes, especially structural-type support in C++20. The file rejects floating/class/void types before C++20, allows broader scalar types in C++20, and then systematically explains why many class types are non-structural (`RRef`, private/protected bases or members, mutable fields, atomic members, etc.); this is a major diagnostics-quality test for modern NTTP support.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p8-cxx20.cpp`
Purpose: C++20 template parameter objects and constant destruction. `B` / `C` show NTTP object constness and address identity, `check` verifies same-type same-value objects coalesce, and `ConstDestruction` checks that NTTP objects must be constant-destroyable, including in SFINAE contexts; the main risk area is constant-expression evaluation of destructors.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p8.cpp`
Purpose: positive equivalence/adjustment rules for NTTP declarations. `A` shows array parameters adjust to pointers, and `B` shows function parameters adjust to function pointers, including through a typedef.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p9-0x.cpp`
Purpose: C++11 rules for default template arguments on packs, friend templates, and out-of-class definitions of members of class templates. It rejects defaults on parameter packs, friend template declarations with defaults, and attempts to add defaults in member definitions of class templates; `PR8748` and `PR10069` supply regressions around where defaults are and are not allowed.

## `sources/llvm-project/clang/test/CXX/temp/temp.param/p9.cpp`
Purpose: pre-C++11 behavior for default template arguments on function templates and member definitions. The top-level function templates warn as C++11 extensions, `X0<N>::f` rejects adding a default in the out-of-class definition, and the friend template-template parameter default in `X1` is invalid.

## `sources/llvm-project/clang/test/CXX/temp/temp.pre/p6.cpp`
Purpose: enforces that templates cannot have C linkage. `GH46386` rejects an abbreviated function template in `extern "C"`, and `extern_c_templates` walks through ordinary templates, member templates, partial specializations, explicit specializations, and some explicit instantiations under C linkage; study note: the file intentionally documents rough recovery in some invalid cases.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/p3.cpp`
Purpose: dependent-name disambiguation around `typename` and `template` in declarations and friend declarations. `A<T>::B<U>` and alias `C` are used in return types, constructors, pointer-to-member forms, and friends; the main risks are missing-`typename` / missing-`template` diagnostics and the fact that some odd constructor-like alias cases are accepted or only warned about.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/p4.cpp`
Purpose: C++20 implicit-`typename` context rules. Inside `f<T>`, `g<T>`, namespace-scope declarations, lambda parameter lists, template-parameter defaults, friend declarations, and conversion operators, the file distinguishes where `T::type` / `T::tclass` are treated as types automatically and where explicit `typename` is still required; this is a high-value parser/Sema conformance test.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.dep.res/temp.point/p1.cpp`
Purpose: XFAIL documenting a point-of-instantiation / ADL bug. `X0::test_f0` calls `f0(t)` before `N::f0(B&)` is declared, and strict two-phase behavior should not find the later overload; the integration note is explicit: Clang instantiates too late and therefore sees too much.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.dep/p3.cpp`
Purpose: dependent-base and current-instantiation lookup rules across nested classes and explicit specializations. `B0`, `E1`, `E2`, and especially `PR14402::A` exercise when names from the current instantiation or a future specialized base are or are not visible; the main study point is how instantiation can retroactively make a nested class derive from a base that changes lookup outcomes.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.dep/temp.dep.constexpr/p2-0x.cpp`
Purpose: C++11 value-dependence rules for potentially-constant variables, references, and constexpr objects under the experimental constant interpreter. `T<n>::T()` forms `S<...>` instantiations through locals like `k`, `p`, `i`, `i2`, `x`, `y`, and `z`, distinguishing which remain value-dependent and which become concrete too early; the risks are exactly the expected “undefined template” failures when a supposedly dependent expression is actually not dependent.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.dep/temp.dep.constexpr/p2.cpp`
Purpose: pre-C++11 vs C++11 comparison of value-dependence for const locals and references in templates. `k` initialized from `n` is dependent in both modes, but the reference `i` is not a valid integral constant expression in C++98; integration is language-mode-sensitive constant-expression semantics.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.dep/temp.dep.type/p1.cpp`
Purpose: CWG1056 current-instantiation behavior through alias templates. `B<T> = A<T>` sometimes still names the current instantiation and sometimes not, so `B<T>::C` can be accepted without `typename` in one specialization and require it in another; the out-of-line `void B<T>::g()` warning covers declarative use of an alias template in a nested-name specifier.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.dep/temp.dep.type/p4.cpp`
Purpose: exhaustive current-instantiation lookup matrix. `N0::B` checks which names are found as types, data, and functions through unqualified lookup, qualified lookup, `this`, pointers, refs, and dependent bases; `N1` tests missing `template` after dependent member access, while `N2`..`N5` cover arrow operators, operator lookup, dependent expressions, and lambda-substitution notes. This file is central for understanding Clang’s current-instantiation and dependent-member lookup behavior.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.local/p1.cpp`
Purpose: C++17 injected-class-name rules for class templates and nested class templates. `A<T>::B::C` uses injected names as template names, type names, template-template arguments, and friend targets, and overloads of `use` confirm the meaning changes with and without explicit `<...>`; the instantiated `A<char>` path intentionally provides a failing case for study.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.local/p3.cpp`
Purpose: injected-class-name lookup ambiguity plus parser recovery after malformed class-template syntax. `Derived::Base` is ambiguous because `Derived` inherits both `Base<int>` and `Base<char>`, and `PR6717` intentionally omits a semicolon after `WebVector` so later lines are parsed badly, producing different diagnostics before and after C++17.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.local/p6.cpp`
Purpose: negative tests for shadowing template parameters in nested scopes. It covers type and non-type template parameters across nested templates, members, locals, friends, namespace aliases, structured bindings, and more; integration is scope enforcement and diagnostic production, with several comments noting wording rough edges.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.local/p7.cpp`
Purpose: positive local-scope lookup case showing a template parameter `B` in `A<B>::f` does not prevent access to member `int B;` inside the class. The function returns the data member, not the template parameter type; this is a compact lookup regression.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.local/p8.cpp`
Purpose: tests lookup order between function template parameters, nested class template parameters, enclosing class members, and outer template parameters in out-of-class member definitions. The `SearchClassBetweenTemplateParameterLists` namespace is the key section; the risk/study note is that many intentionally failing definitions prove lookup hits a class member or earlier template parameter sooner than a later parameter name.

## `sources/llvm-project/clang/test/CXX/temp/temp.res/temp.local/p9.cpp`
Purpose: demonstrates lookup in a template deriving from `A` where a template parameter named `B` resolves to `A::B` as a type, but lowercase `a` is not a type and thus `a c;` fails. `b.g()` also fails because `A::B` lacks `g`; the file is about inherited member/type lookup precedence.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/cxx1y-variable-template-no-body.cpp`
Purpose: syntax and recovery for explicit instantiation / specialization declarations of variable templates. `pi`, `pi0`, and `pi1` check too-few template arguments, mistaking a normal variable definition for an instantiation, and explicit-instantiation declarations that really look like explicit specializations; study note: the file is explicitly about diagnostic recovery, not template semantics.


