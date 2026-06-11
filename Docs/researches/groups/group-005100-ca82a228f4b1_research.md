## `sources/llvm-project/clang/test/CXX/temp/temp.spec/func.spec.cpp`
Access-control conformance test for explicit specializations / explicit instantiations under `[temp.spec]` 13.9/6. Key fixtures are `A`/`E`, many `func*` templates, and `StealClass`; the file distinguishes where private/protected names are permitted in declarators versus still rejected in bodies, default arguments, and related subcontexts, with `expected-error` markers encoding the intended Sema behavior.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/no-body.cpp`
Negative parser/recovery test for malformed explicit instantiations and out-of-scope specializations, run across C++98/C++11 and `-fixit`. Symbols `f/g/x/y`, `f0/g0/x0/y0`, and namespace blocks like `good`, `unsupported`, `args_bad` check that Clang diagnoses “instantiation with body”, wrong scope, and recovery paths as if the user meant a definition or specialization.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/p5.cpp`
Regression test for duplicate explicit instantiation detection. `f`, `X0<int>`, `X0<float>::f`, nested `Inner`, and static member `value` are each instantiated twice; notes/errors verify duplicate tracking across free functions, class templates, members, unions, and variables without being confused by nested-class redeclarations.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/part.spec.cpp`
Large access-control matrix for partial and full specializations, especially the rule that access checks are relaxed for template arguments in specialization heads but not in bodies/bases/member specs that still require access. `TestClass` provides public/protected/private types, aliases, functions, and constants; the `IT*`, `CT*`, `PCT*`, `CTT*`, and `PCTT*` template families probe explicit instantiations, full specializations, partial specializations, nested templates, dependent-template specialization limits, and access failures in base clauses.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/examples.cpp`
Example-heavy regression file for explicit specialization syntax on typedef-qualified, nested, and member-template entities. Namespaces `PR5907`, `PR9421`, `PR8277*`, `PR8708`, `PR9482`, `PR9668`, `PR9877`, `PR9913`, and `spec_vs_expl_inst` encode historical bugs around out-of-class definitions, nested template specialization syntax, extraneous `template<>`, and ordering of specialization versus explicit instantiation.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p1.cpp`
Positive coverage for `[temp.expl.spec]` p1 categories: function template, class template, member function, static data member, member class, member class template, and member function template explicit specializations. `NonDefaultConstructible` is the failure trigger that would make implicit instantiation ill-formed, so the study point is that explicit specializations suppress those bad primary-template instantiations.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p10.cpp`
Minimal incomplete-type test for an explicitly specialized class declaration without definition. `X<int>* p` is fine, while `X<int> x` must fail because the specialization is only forward-declared.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p11.cpp`
Small positive syntax test showing that an explicit specialization can use deduced template arguments in the declarator. `sort(Array<int>&)` specializes `sort` without re-spelling the argument list in template-id form beyond `template<>`.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p12.cpp`
Version-sensitive test for `constexpr` on explicit specializations of member functions and members of implicitly instantiated class template specializations. `A::f0/f1` and `B::g*/h*` expose the C++11 versus C++14 difference where `constexpr` non-static members stop being implicitly `const`, so matching and redeclaration diagnostics intentionally diverge by language mode.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p13.cpp`
Very small redeclaration case: after `template<> void f(int) {}`, a plain `void f(int) {}` follows. The file exists to pin how Clang treats the specialization definition versus a later non-template definition of the same signature.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p14-23.cpp`
C++20 constrained-member specialization test. `N0::A<I>::f/g/h` and `N1::A<I>::f/g` verify that explicit specializations select the right constrained member overload, reject ambiguous matches when multiple constrained declarations fit, and fail when no declaration matches a specialization target.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p14.cpp`
IR-generation test for linkage of explicit specializations, especially `inline` versus non-`inline`. `FileCheck` on emitted LLVM verifies ordinary definitions for `g<int>`, `X<int>::f`, `X<int>::h` and `linkonce_odr` for inline specializations such as `f<int>` and `X<int>::g`.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p15.cpp`
Static data member specialization test distinguishing declaration from definition. `X<T,U>::member` primary definition intentionally fails for `NonDefaultConstructible`, while `template<> NonDefaultConstructible X<..., long>::member;` is only a declaration and therefore valid until an actual use instantiates the bad primary.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p16.cpp`
Syntax and pedantic-diagnostics coverage for member template specialization forms. It checks correct nesting of `template<>`, rejects specializing a member of an unspecialized template (`PR10024`), and has a broad “extraneous template parameter list” matrix for structs, variables, functions, member classes, enums, and static members.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p17.cpp`
Nested-member specialization syntax test. `A<T1>::B<T2>::mf` requires two `template<>` levels when specializing both outer and inner templates, and the `test1` namespace also checks that static data member definitions of specialized class templates require or forbid `template<>` depending on whether the enclosing class is still a template.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p18.cpp`
More nested-member specialization matching tests. `A<long>::B` is explicitly specialized as a class template, after which a member specialization for `A<long>::B<double>::mf1` no longer matches; the file also has a “does not refer” case for trying to specialize a member on an unspecialized outer template parameter.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p19.cpp`
Tests explicit specialization of a member class template and member function template while leaving the outer class template unspecialized except for one specialization (`X<int>`). The key observation is that `X<int>::Inner<U>` and `X<int>::f(int,U)` behave differently from `X<long>` primary-template behavior, and use-sites trigger the intended instantiations/diagnostics.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p2-0x.cpp`
C++11-era namespace-placement test for explicit specializations, extended to variable templates and inline namespaces. `N0::X0`, `v0`, `v1`, member classes/templates/functions, and the inline-namespace block verify which enclosing namespace is required, what qualifies as redefinition, and how explicit specialization lookup works with `using` and `::` qualification.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p2-20.cpp`
C++20 storage-class test for explicit specializations and explicit partial specializations of variables/functions/members. It deliberately applies `static` where forbidden, distinguishes member versus out-of-class rules, and also rejects attempts to template non-static data members.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p2.cpp`
Pre-C++20 counterpart of the namespace-placement specialization tests. It covers function templates, class templates, member functions, static members, member classes/templates/functions, and the `PR8979` in-class specialization case; the main study note is that specializations must appear in an enclosing namespace of the primary template, not merely where the name is visible.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p20-2.cpp`
Friend-declaration restriction test. `A<T>` attempts `template <> friend void f<>(int) {}` and the test ensures Clang rejects explicit specializations declared in friend contexts without crashing during later implicit instantiation of `A<int>`.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p20.cpp`
Another friend-context restriction test covering both function and class templates. `X` and `PR41792` show that explicit specializations cannot be introduced as friends, while non-specialized friend declarations like `friend void f<float>(float);` remain valid.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p21.cpp`
Default-argument prohibition test for explicit specializations. `X<int>::mf1`, `X<int>::mf2<int>`, and a partially specialized member-template definition all try to add defaults and are rejected, whereas a member of a fully specialized class (`X<float>::mf1`) may define a default argument normally.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p3.cpp`
Lookup-scope sanity check for explicit specialization names. `N::X` exists only in namespace `N`, so `template<> class X<int>` at global scope must fail with an undeclared-template diagnostic and suggestion.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p4.cpp`
Demonstrates that bad primary-template members would diagnose on instantiation, then shows explicit member specializations can prevent those failures for one specialization (`X<IntHolder,long>`). It also rejects `template<> X<IntHolder, long>::X() {}` because an implicitly declared constructor is not a template member specialization target.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p5-example.cpp`
Standards-example syntax test for members of explicitly specialized class templates and their nested classes/templates. It shows where `template<>` is omitted (`A<int>::f`, `A<char>::B::f`) and where it must still appear for member class templates; the final two cases are deliberate counterexamples.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p5.cpp`
Declaration-only specialization test. `X<IntHolder,long>::f`, `Inner`, and `value` are specialized without definitions; uses prove that declarations suppress primary-template instantiation for `f` and `value`, but an incomplete forward-declared specialized nested class still cannot be instantiated.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p6.cpp`
“After instantiation” rejection test. Uses of `X0<int>` members cause implicit instantiation first, and later explicit specializations of `f`, `g<int>`, `Nested`, `member`, and even `X0<int>` itself must be diagnosed as too late.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p7.cpp`
Constant-evaluation test for explicitly specialized member templates, variable templates, and nested class templates under defined versus undefined primaries. `Undefined::A` shows that specialization bodies can refer to other specializations that are still undefined, producing non-constant-expression failures, while `Defined::A` and `Dependent::A` verify the same patterns succeed when all referenced definitions exist.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p8.cpp`
C++20 constrained specialization acceptance test. `A<T>` and `D<T>` use requires-clauses on members and then explicitly specialize selected overloads/member templates; the `static_assert`s check that specialization selection coexists correctly with constrained overload resolution.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.expl.spec/p9.cpp`
Positive test for specializing a class template outside its namespace with names from that namespace still available. `N::Y<double>` is forward-declared inside `N`, then defined outside as `N::Y<double>` and uses `NumElements` from `N`.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p1-0x.cpp`
C++11 explicit-instantiation restriction test. It forbids `inline`/`constexpr` on explicit instantiations and rejects attempts to explicitly instantiate an enum or a non-template member (`Z<int>::t`).

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p1-emit.cpp`
LLVM emission test for explicit instantiation of static data members. `template int X<int>::member1/member2;` must produce `weak_odr` globals, while ordinary implicit instantiation in `get` uses `linkonce_odr`/`external` according to whether an initializer exists.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p1.cpp`
Breadth test for explicit instantiation of class templates, function templates, member class templates, member functions, nested classes, and static members. The primary templates intentionally contain invalid operations (`++t`, incomplete members, bad assignments, impossible initializers) so explicit instantiation sites become the diagnostic trigger points.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p10.cpp`
Ordering test for `extern template` versus explicit instantiation definitions. After `template struct X0<int>;`, later `extern template` declarations for its members and the class itself are invalid because an explicit instantiation definition already appeared; the file also uses `void*` to create member-definition diagnostics when actually instantiated.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p12.cpp`
Access-control test for explicit instantiations and explicit specializations. `test1::Temp<A::Private>` shows explicit instantiation may name private types in its declarator context, while `test2` checks similar relaxation for explicit specialization declarations/definitions but still rejects an ordinary member body that names a private type.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p2.cpp`
Namespace-placement test for explicit instantiations. It uses standard examples plus `using namespace N` to show that name visibility is insufficient in C++11+: the instantiation must occur in the template’s namespace, with C++98 downgraded to warnings.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p3-0x.cpp`
Positive inline-namespace test for explicit instantiations. Templates declared in `has_inline_namespaces::inner` may be explicitly instantiated either in `has_inline_namespaces` or with fully qualified names outside it; the file covers functions, classes, member classes/templates, member functions, and static members.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p3.cpp`
Scope-availability test for explicit instantiation prerequisites. It verifies that function declarations, class template definitions, member template definitions, and member class definitions must be in scope before explicit instantiation, except that a class template definition alone is enough to instantiate not-yet-defined members (`PR7979`).

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p4.cpp`
Undefined-definition and no-effect-after-specialization test. It rejects explicit instantiation of undefined functions/member functions/static members, and then warns that explicit instantiations of `f0<long>`, `X0<long>::f1`, `Inner`, `value`, and `X0<double>` have no effect after explicit specialization already exists.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p5.cpp`
Explicit-instantiation lookup test for undeclared/non-template classes and namespace placement. `Z<int>` and `Q<int>` are hard failures, while `using N::Y; template class Y<int>;` documents the standard-vs-implementation tension for out-of-namespace explicit instantiation visibility.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p6.cpp`
Positive explicit-instantiation examples with deduced template arguments and a late explicit specialization of `hash<S>`. It confirms `template void sort<>(Array<int>&);`, `template void f0<>(double, float*);`, and specialization-after-use patterns that remain valid because no problematic instantiation occurs first.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p7.cpp`
Explicit instantiation of class template with function-type parameter. The primary template is invalid for `T = int(int)` because member storage and pointer arithmetic on function types are ill-formed, but explicit specializations of `MemberClass`, `f0`, and `static_member` for `int(long)` prevent those diagnostics for that one instantiation.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p8.cpp`
C++11 test that explicit class instantiation does not instantiate undefined members until needed. `template class X0<int(int)>;` is okay before `MemberClass`, `f0`, and `static_member` definitions exist, while `template struct X1<int>;` and later `X1<char>` force enum instantiation diagnostics.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p9-linkage.cpp`
IR linkage test for `extern template`. For `X0<int*>`, non-inline inline/member differences are checked in LLVM: some functions are `available_externally`, some remain declared, and free templates `f0`/`f1` show how `extern template` suppresses or preserves emitted definitions.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.explicit/p9.cpp`
Semantic counterpart to the linkage test. `extern template struct X0<int*>;` suppresses instantiation of some members, but calls to `f0(ip)`/`f1(ip)` versus `f0(fp)`/`f1(fp)` show exactly which uses still instantiate and therefore surface the bad pointer-conversion diagnostics.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.inst/p1.cpp`
Implicit-instantiation behavior test for enums and static data members. It distinguishes what class template instantiation pulls in immediately (scoped enum declarations, static member declarations) versus what is instantiated only when needed (unscoped enum definitions, local enums in function templates), with errors positioned to reveal those boundaries.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.inst/p11.cpp`
Default-argument instantiation test. `A<T>::Allocate` has a default argument `f0<T>()`; calling `x.Allocate()` on `A<int>` forces instantiation of that default argument and thus the invalid `T::MaxSize` lookup.

## `sources/llvm-project/clang/test/CXX/temp/temp.spec/temp.inst/p7.cpp`
Substitution/instantiation edge-case test using `decltype(B ? f<T>() : 0)` and list-initialization. `g` versus `h` show that one branch avoids hard failure while another triggers instantiation notes during substitution, especially in C++17 constant-expression contexts.

## `sources/llvm-project/clang/test/CXX/temp/temp.type/p1-0x.cpp`
Alias-template equivalence test. In `Old`, template-template parameters treat `Y` and alias `Z` as distinct, producing conflicting `using SameType`; in `New`, alias substitution into a normal type template makes `X<Y<int>>` and `X<Z<int>>` the same.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/frameworks/Framework.framework/Headers/Framework.h`
Minimal framework header fixture defining `FRAMEWORK`. The stripping comment is deliberate: scan-deps tests rely on file-size changes after header open/stat to validate caching and framework header handling.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/frameworks/Framework.framework/PrivateHeaders/PrivateHeader.h`
Private framework-header counterpart defining `PRIV`. It exists for tests that distinguish umbrella/public framework visibility from private-header discovery and stat-before-open behavior.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/frameworks/System.framework/Headers/System.h`
Single-enum fixture with `bigger_than_int = 0x80000000`. Useful for system-framework/module tests where a nontrivial token stream is needed but the main concern is path/module resolution, not semantics.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/a/a.h`
Empty sentinel header used only to make inclusion of search path `a` observable in scan-deps pruning tests. No symbols; risk is purely accidental omission or over-pruning of a path.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/b/b.h`
Empty sentinel for search path `b`, paired with `a/a.h` to prove conditional include paths survive or get pruned correctly.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/begin/begin.h`
Empty boundary header marking the front of the header-search path sequence. It lets tests verify preserved ordering after path optimization.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/cdb.json`
Compilation database template for `header-search-pruning.cpp`. Important flags are many `-I` entries, `-fmodules`, `-fcxx-modules`, implicit module building, a fixed cache path, and `-fmodule-map-file`; the test replaces `DIR` and `DEFINES` to compare pruned search-path results.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/end/end.h`
Empty boundary header marking the tail of search paths. Together with `begin.h` it makes the retained order easy to check in JSON output.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/mod.h`
Conditional-include fixture used by path-pruning tests. It always includes `begin.h`/`end.h` and conditionally includes `a.h`/`b.h` under `INCLUDE_A` / `INCLUDE_B`, so module command-line pruning should keep only the actually relevant `-I` paths.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header.h`
Tiny header that conditionally includes `header2.h` under `INCLUDE_HEADER2`. It is the primary content for several module/context-hash tests where the macro-controlled dependency changes module identity.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header2.h`
Minimal second-level header used to make macro-conditioned module dependencies visible. No symbols beyond a comment.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header3.h`
Header that re-includes `header.h`, used by `-fmodule-name=header3` tests to check named-module scanning and modulemap-driven dependency construction.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header_stat_before_open_cdb.json`
Two-entry CDB template for Objective-C and `clang-cl` framework include tests. It exercises `-iframework` handling and header stat-before-open behavior across driver modes.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/headerwithdirname.json`
CDB for the “header named like a directory” test. It supplies both normal Clang and `clang-cl` invocations with `-I DIR`, `-I DIR/foodir`, and `-IInputs`, which is the crucial ambiguity the test resolves.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/headerwithdirnamefollowedbyinclude.json`
Variant CDB for the same directory-name/header-name ambiguity, but without `-IDIR/foodir`. It pairs with a TU that first includes `<foodir>` then `"foodir/foodirheader.h"` to ensure subsequent path resolution is not poisoned.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/module_fmodule_name_cdb.json`
Single-entry CDB that drives scanning with `-fmodule-name=header3`. The important interaction is `-D INCLUDE_HEADER2` plus implicit modules and dependency-file emission, letting tests verify named-module scanning without prebuilt PCM state.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-context-hash/a/dep.h`
Empty dependency header for one context-hash variant. Its significance is path identity (`a/dep.h` versus `b/dep.h`), not contents.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-context-hash/b/dep.h`
Mirror of `a/dep.h` for a second context-hash variant. The file’s location changes the module build command and therefore the strict context hash.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-context-hash/mod.h`
Common module header that includes `"dep.h"`. Because different `-I` roots provide different `dep.h` instances, this file is the pivot for hash divergence tests.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-context-hash/tu.c`
Simple translation unit including `mod.h`. It exists to connect different command lines to the same TU source while yielding different module dependency hashes.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/cdb_pch.json`
CDB for building a PCH under modules/gmodules. The key knobs are `-x c-header`, implicit module maps, `-fmodules-cache-path`, and output to `pch.h.pch`, later consumed by separate TU scans.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/cdb_tu.json`
Companion CDB for a TU compiled with `-include DIR/pch.h`. It drives the test that scanner-generated module dependencies handle shared submodules between the PCH and TU correctly.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/mod_common.h`
Empty common-header fixture reachable from the PCH side. Its only role is to define one side of the “common submodule” relationship.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/mod_common_sub.h`
Empty submodule header included transitively from the TU side. It represents shared module content through a submodule rather than direct inclusion.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/mod_tu.h`
TU header that includes `mod_common_sub.h`. It creates the overlap between TU imports and PCH-provided module content.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/pch.h`
PCH umbrella for this fixture, including `mod_common.h`. It establishes the precompiled side of the shared-module graph.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-submodule/tu.c`
Minimal TU including `mod_tu.h`. It is the consumer whose scan/build should not duplicate module work already represented by the PCH.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-via-submodule/cdb_pch.json`
PCH compile database for the “common via submodule” variant. Same operational role as the prior `cdb_pch.json`, but paired with a different header topology.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-via-submodule/cdb_tu.json`
TU compile database for the “common via submodule” variant. It checks scan/build behavior when shared content is discovered through a TU-side submodule include path.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-via-submodule/mod_common.h`
Empty header representing module content shared between PCH and TU in this variant.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-via-submodule/mod_tu.h`
Empty TU header; the real overlap is introduced through a module/submodule map elsewhere rather than source text here.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-via-submodule/mod_tu_sub.h`
TU-side subheader that includes `mod_common.h`. It makes the shared common header reachable through a submodule chain rather than directly.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-via-submodule/pch.h`
PCH umbrella that includes `mod_common.h`, establishing the precompiled module dependency overlapping with the TU’s submodule path.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch-common-via-submodule/tu.c`
Minimal TU including `mod_tu.h`. The interesting behavior comes from module scanning, not source complexity.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/cdb_pch.json`
General modules+PCH build CDB. It feeds tests that later inspect module format or explicit module build products derived from scanner JSON.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/cdb_tu.json`
General TU-with-PCH compile database. Combined with scanner output, it verifies that the TU side uses correct explicit module dependencies.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/cdb_tu_with_common.json`
Variant TU CDB for a TU that also includes a common header directly. It stresses deduplication and proper explicit module dependency generation when PCH and TU overlap more directly.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/mod_common_1.h`
Comment-only header representing one common module input. Presence and path matter more than contents.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/mod_common_2.h`
Second common module input, used to distinguish PCH-only versus TU-only shared content.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/mod_pch.h`
PCH-side header that includes `mod_common_2.h`. It helps create a module graph where the PCH reaches both common headers.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/mod_tu.h`
TU-only header for the baseline modules+PCH test. It is intentionally empty to keep the graph shape controlled by module maps and include structure elsewhere.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/mod_tu_with_common.h`
TU-side header including `mod_common_1.h`. It creates extra overlap with the PCH when compiling `tu_with_common.c`.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/pch.h`
PCH root including both `mod_common_1.h` and `mod_pch.h`. It is the precompiled include whose dependency graph later gets mirrored in scan-deps output.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/tu.c`
Baseline TU including `mod_tu.h`. Used in module-format and PCH interaction tests.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-pch/tu_with_common.c`
Variant TU that directly includes `mod_common_2.h` and `mod_tu_with_common.h`. It increases shared dependencies with the PCH to validate common-submodule handling.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules_cdb.json`
Primary multi-entry compile database for module-scanning output tests under the normal Clang driver. It mixes multiple commands for the same TU, optional `-D INCLUDE_HEADER2`, varying `-o`, and implicit-module flags to verify deduping and context-hash-sensitive module emission.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules_cdb_clangcl.json`
`clang-cl` mirror of `modules_cdb.json`. Important because scan-deps must canonicalize MSVC-style argument spelling while still generating the same dependency graph shape.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/no-werror.json`
Two-entry CDB used to verify that scan-deps drops or neutralizes `-Werror` style behavior appropriately. It spans both Clang and `clang-cl` frontends with `-std=c++17 -Weverything -Werror`.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/preprocess_minimized_pragmas.h`
Preprocessor-fixture header for minimized scanning mode. It exercises `#pragma push_macro/pop_macro`, macro-expanded pragma arguments, conditional includes of `a.h`/`b.h`, and `#pragma include_alias`, so the risk area is missed dependencies when pragma effects are not modeled.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/preprocess_minimized_pragmas_cdb.json`
CDB with Linux and Windows targets for the pragma-minimization test. The target switch is important because `#pragma include_alias` only behaves specially with MS extensions.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/regular_cdb.json`
Baseline non-modules compile database for standard dependency scanning. It covers `-E`, `-fsyntax-only`, `-MD/-MF`, and multiple output spellings so scan-deps can reproduce direct include dependencies without module logic.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/regular_cdb_clangcl.json`
`clang-cl` counterpart to `regular_cdb.json`, exercising MSVC-style output file spelling and diagnostic/dependency-file flags in plain preprocessing mode.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/relative_directory.json`
CDB verifying that scan-deps resolves relative paths against each command’s `directory`. One entry uses a file path relative to `DIR`, the other changes the working directory to `DIR/Inputs` and compiles `relative_directory_input2.cpp` with `-I.`.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/removed-args/header.h`
Simple header including `mod_header.h`. It is a dependency anchor for tests about arguments removed from canonical module commands.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/removed-args/mod_header.h`
Empty header participating in removed-args/module canonicalization tests.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/removed-args/mod_tu.h`
Empty TU-side header for the same removed-args fixture set.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/removed-args/tu.c`
Minimal TU including `mod_tu.h`, used where the interesting behavior is argument rewriting in generated module commands.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/resource_directory/mod.h`
Empty module header for resource-directory related tests; only path identity matters.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/resource_directory/tu.c`
Minimal TU including `mod.h`, again serving as a stable source when testing scan-deps command normalization around resource directories.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/static-analyzer-cdb.json`
CDB for static-analyzer driver mode under both Clang and `clang-cl`. It ensures scan-deps tolerates `--analyze` invocations rather than only compile/preprocess actions.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/strip_diag_serialize.json`
Single-entry CDB with `--serialize-diagnostics /does/not/exist`. The fixture is for tests ensuring secondary diagnostic serialization arguments are stripped or neutralized during scanning.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/subframework_header_dir_symlink_cdb.json`
Two-entry CDB for subframework header-directory symlink behavior. It mixes `-iframework`, `-F`, macros, and path normalization through `frameworks_symlink/../frameworks_symlink` to catch canonicalization bugs.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/symlink_cdb.json`
Simple two-entry CDB for symlink path tests. Same include root, different TUs; the interesting behavior is whether scan-deps reports stable file identities across symlinked accesses.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/sys-header.h`
Tiny system-header fixture defining `MACRO 201411`. It is used where system-header treatment or resource-directory behavior matters more than content.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/target-filename-cdb.json`
Large CDB matrix covering many `-o`, `-oX`, `/o`, and `/Fo` spellings for Clang and `clang-cl`. Its integration role is to verify how scan-deps infers target filenames from driver-style output arguments, including repeated outputs where the last spelling should win.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/vfsoverlay.yaml`
VFS overlay mapping virtual `not_real.h` to `Inputs/header.h`. This is the source of truth for tests that ensure scan-deps respects overlays while still tracking real file dependencies correctly.

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/vfsoverlay_cdb.json`
CDB for overlay tests under both Clang and `clang-cl`, passing `-ivfsoverlay` through normal and `-Xclang` spellings.

## `sources/llvm-project/clang/test/ClangScanDeps/Wsystem-headers-in-module.c`
End-to-end split-file test for `-Wsystem-headers-in-module=sys_mod`. Embedded module maps, system headers, and `FileCheck` verify that diagnostics appear only for the named system module (`sys_mod.h`) and not for other system modules/headers when using explicit modules.

## `sources/llvm-project/clang/test/ClangScanDeps/_Pragma-once.c`
Regression test that dependency scanning honors `_Pragma("once")` outside macros. Split subfiles `a.h` and `b.h` intentionally include each other; success means scan-deps terminates like ordinary preprocessing rather than looping.

## `sources/llvm-project/clang/test/ClangScanDeps/build-session-validation-outdated-module.c`
High-value concurrency/incremental-build regression. It synthesizes changing `target.h` versions, expensive headers, shared module cache, and parallel TUs to ensure build-session validation rejects/rebuilds outdated loaded modules instead of reusing stale in-memory PCM contents.

## `sources/llvm-project/clang/test/ClangScanDeps/build-session-validation-relocated-modules.c`
Regression for incremental builds where a newer framework appears earlier on the search path. The split framework tree and `DEPS1/DEPS2` checks verify that a rebuilt module (`MovedDep`) switches to the preferred framework location after invalidation instead of staying bound to an old cached path.

## `sources/llvm-project/clang/test/ClangScanDeps/depscan-lex-has-include.c`
Lexer-focused dependency-scan test for `__has_include`. It verifies that `<something/something.h>` is treated as a literal header-name token regardless of a `something` macro, and that malformed syntax still surfaces parser-style diagnostics.

## `sources/llvm-project/clang/test/ClangScanDeps/diagnostic-pragmas.c`
Checks that dependency scanning respects diagnostic pragmas closely enough to avoid introducing extra errors compared with normal compilation. The embedded module includes a non-modular include under `#pragma clang diagnostic ignored`, so scan-deps must not mishandle warning state.

## `sources/llvm-project/clang/test/ClangScanDeps/diagnostics.c`
JSON-output test showing scan-deps preserves non-fatal diagnostic configuration. The command intentionally uses an invalid iOS simulator target plus `-Wno-error=invalid-ios-deployment-target`; the important result is successful JSON with module/TU deps and no hard error.

## `sources/llvm-project/clang/test/ClangScanDeps/empty.cpp`
Very small CLI error-path test: scanning a nonexistent source in `p1689` mode should report both missing-file and no-input-files errors. No code symbols; this guards user-facing diagnostics.

## `sources/llvm-project/clang/test/ClangScanDeps/error.cpp`
Another error-propagation test. One case scans a missing TU, the other a TU including a missing header; the test ensures scan-deps prefixes diagnostics with the “while scanning dependencies for …” context and preserves underlying Clang errors.

## `sources/llvm-project/clang/test/ClangScanDeps/generate-modules-path-args.c`
Tests how scan-deps regenerates module-side `-serialize-diagnostic-file`, `-dependency-file`, and `-MT` arguments from TU inputs. The split module `Mod` and TU verify presence/absence of those args, plus insertion of `-module-file-deps=direct` in both module and TU commands.

## `sources/llvm-project/clang/test/ClangScanDeps/has_include_if_elif.cpp`
Preprocessor test covering `__has_include` in both `#if` and `#elif`, directly and via macros. The expected dependency list includes all four headers, so the study point is that scan-deps must evaluate these forms conservatively enough to capture real header references.

## `sources/llvm-project/clang/test/ClangScanDeps/header-search-case-sensitivity.c`
Case-preservation regression for reused `FileManager` state on case-insensitive filesystems. Two TUs visit `DIR/dir2/ARM` and `DIR/dir2/arm`; the test ensures dependency output preserves the user-visible spelling `ARM/upper.h` rather than a cached lowercase variant.

## `sources/llvm-project/clang/test/ClangScanDeps/header-search-pruning-transitive.c`
Tests that header-search pruning retains transitive dependency paths to keep module graphs deterministic. Module `X` includes `Y`, and `Y` may or may not find `a.h`; the core check is that two different `Y` hashes imply two different `X` hashes rather than one `X` depending on incompatible `Y` variants.

## `sources/llvm-project/clang/test/ClangScanDeps/header-search-pruning.cpp`
Front-end test for `-optimize-args=header-search`. By swapping `INCLUDE_A` / `INCLUDE_B` in the CDB, it checks that the generated module command keeps only needed `-I` entries and preserves their order.

## `sources/llvm-project/clang/test/ClangScanDeps/headerwithdirname.cpp`
Regression for an include target whose name collides with a directory component. The TU includes `<foodir>`, and scan-deps should report the actual `Inputs/foodir` file dependency rather than confusing it with `foodir/` search directories.

## `sources/llvm-project/clang/test/ClangScanDeps/headerwithdirnamefollowedbyinclude.cpp`
Follow-up to the prior test, adding `"foodir/foodirheader.h"` after `<foodir>`. It ensures the first include does not corrupt later quoted-include resolution or reported dependencies.

## `sources/llvm-project/clang/test/ClangScanDeps/implicit-target.c`
Driver-parsing test for implicit target deduction from executable name such as `x86_64-w64-mingw32-clang`. The JSON CDB is intentionally sparse/awkward; the expected scan result must include canonical `-triple x86_64-w64-windows-gnu`.

## `sources/llvm-project/clang/test/ClangScanDeps/line-directive.c`
Dependency accuracy test in the presence of `#line`. `header.h` and `tu.c` remap apparent filenames to `other.h`/`other.c`, but scan-deps should still report real on-disk file dependencies rather than line-directive spellings.

## `sources/llvm-project/clang/test/ClangScanDeps/link-libraries.c`
Module-by-name JSON test for propagated link metadata. Split module maps define framework-backed module `Framework` and module `transitive` with `link framework "libTransitive"`; scan output must surface `link-libraries` for those modules while preserving normal module dependency edges.

## `sources/llvm-project/clang/test/ClangScanDeps/macro-expansions.cpp`
Regression that dependency scanning handles ordinary macro expansion and built-in feature macros without losing includes. `FN_MACRO(a)` guards `header1.h` and `__has_cpp_attribute(clang::fallthrough)` guards `header2.h`; both should appear in deps.

## `sources/llvm-project/clang/test/ClangScanDeps/module-format.c`
End-to-end test that scanner-generated internal modules are raw ASTs even when the real build outputs object-format PCMs/PCHs under `-gmodules`. It scans/builds PCH and TU flows, then uses `-module-file-info` to distinguish cache artifacts (`raw`) from explicit build outputs (`obj`).

## `sources/llvm-project/clang/test/ClangScanDeps/module-in-stable-dir-by-name.c`
By-name module scan for a sysroot/include path considered stable. The check is that JSON marks `SysA` with `"is-in-stable-directories": true`, preserving the modulemap/header path under `Sysroot/usr/include`.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-by-name-detailed-preprocessing-record.c`
UAF regression for scanning multiple modules by name with `-detailed-preprocessing-record`. Modules `A` and `B` are trivial; the real purpose is proving scan-deps can reuse a compiler instance and tear down PP callbacks safely between by-name scans.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-byname-dup-module-decl-diag.c`
Negative test for duplicate module declarations seen across separate module maps during by-name scanning. Scanning `B` first loads one `B`; scanning framework `A` later encounters another `B` declaration and must emit a clean redefinition diagnostic instead of returning malformed dependency data.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-canononical-module-map-case.c`
Case/canonicalization regression with VFS overlays and framework modules. `tu.m` imports `<fw/One.h>` through a case-insensitive overlay, and the test verifies scan-deps reports the canonical module map path spelling `FW.framework/Modules/module.modulemap` and proper framework link metadata.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-cc1.cpp`
Checks scan-deps can consume `clang -cc1` command lines directly, not only driver-mode invocations. The trivial module/header pair just exists to make dependency emission observable.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-cwd.c`
Optimization-sensitive context-hash test for working-directory pruning. Several CDB variants change only the compiler cwd or add relative paths; with `-optimize-args=all` hashes should collapse when safe, but not when relative-path-sensitive arguments remain or cwd optimization is disabled.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-from-named-module.cpp`
Checks integration between named C++ modules (`A`, `B`) and Clang header modules (`root`) under driver-generated compile commands. The key study point is that named-module inputs preserve canonical module build commands for the shared Clang module and do not generate extra internal scanning PCMs.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-ignore-macros.c`
Verifies `-fmodules-ignore-macro=FOO` removes macro `FOO` from the module’s canonical command/hash while leaving it present in the TU command. Three TUs demonstrate plain, macro-defined, and ignored-macro cases producing two distinct module hashes.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-module-map-path.c`
Ensures modulemap path spelling participates in the context hash. Renaming `module.modulemap` to `module.map` between scans must change both module command line and resulting hash, even though the logical module contents are unchanged.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-outputs.c`
Tests that secondary outputs like dependency files affect module context hashes. TU `tu1.c` uses `-MD -MF`, `tu2.c` does not; the scanner should therefore produce two `Mod` variants with distinct canonical module commands.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-warnings.c`
Same structure as the outputs test, but with warning flags. Presence or absence of `-Wall` must create distinct module hashes and corresponding TU-to-module edges.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash.c`
Core strict-context-hash regression. The same module `mod` is discovered through different include roots (`a` vs `b`) and optional flags; scan output must treat those as distinct module instances with different hashes and file deps, not as one merged dependency.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-current-modulemap-file-dep.c`
VFS overlay test ensuring module command lines may reference virtual modulemap paths, but JSON `file-deps` should still record the real on-disk module map. The split overlay plus `header-impl.c` isolates that distinction cleanly.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-cycle-deadlock.c`
Concurrency deadlock regression for cyclic implicit modules. `m.h` includes `n.h` and vice versa with debug sleeps; parallel scan-deps must fail with explicit cyclic-dependency diagnostics rather than hanging on module locks.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-debug-dir.c`
Checks that current-directory optimization strips `-fdebug-compilation-dir` from module commands so module debug info does not embed the TU’s cwd. After generating a module rsp from scan output, `llvm-dwarfdump` confirms no `DW_AT_comp_dir`.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-dep-args.c`
Exercises explicit module dependency argument generation. It compares default cache-based PCM paths versus `-module-files-dir`, and lazy (`-fmodule-map-file` + named `-fmodule-file=`) versus eager (`-fmodule-file=` only) loading of dependencies for modules and TU commands.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-disable-free.c`
Simple check that generated cc1 commands include `-disable-free`, matching the scanner’s memory-management expectations for module builds.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-extern-submodule.c`
Tests dependency discovery with `extern module` submodules and Objective-C `@import`. Module `first` includes `second/sub.h`, which imports `third`; scan output must include the right modulemap file deps and only necessary explicit module args without redundantly naming transitive submodule maps.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-file-path-isolation.c`
Symlink/path-isolation regression. `B.h` includes symlink `Z.h -> A.h`; scan-deps should attribute module `A` to real file `A.h` and avoid leaking symlink spelling from outside-module contexts into module-internal dependencies.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mod-name.c`
By-name module scan for one root module with direct/transitive dependencies. The split module tree is minimal; the point is that scan-deps emits a full module closure with proper `clang-module-deps`, `file-deps`, and no translation units.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mult-mod-names-diagnostics.c`
Mixed valid/invalid by-name scan test. Requested modules `modA,root,modB,modC,root2` should yield clean JSON for `root`/`root2` while independently reporting fatal “module not found” diagnostics for each missing module.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mult-mod-names.c`
Positive multi-root by-name scan. Requesting `root,root1,direct` should produce a merged module set where shared dependency `direct -> transitive` is represented once per hash, and no TU section is needed.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-output-tu-order.c`
Output-order stability test. Two CDB entries compile the same `tu.c` with `-DONE` and `-DTWO`; the JSON `translation-units` array must preserve input order.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full.cpp`
Large experimental-full JSON regression for implicit modules under both Clang and `clang-cl`. `header.h` optionally includes `header2.h`, so the test checks distinct hashes/PCM paths for `header1` with and without `INCLUDE_HEADER2`, suppression of implicit-module flags in generated commands, and stable TU deduplication across multiple compile commands.

## `sources/llvm-project/clang/test/ClangScanDeps/modules-has-include-umbrella-header.c`
Regression for framework private-header visibility after a module uses `__has_include(<FW/B.h>)`. The scan must still treat later importer-side `<FW/B.h>` includes as coming from module `FW_Private`, not as textual headers, and the TU file deps should include the actual private header path.
