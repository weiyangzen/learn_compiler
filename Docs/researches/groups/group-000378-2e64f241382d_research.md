## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-shlib-func-lib.cc`
Purpose: shared-library side of a breakpoint test. Symbols/deps: defines only `int foo()` with an in-source breakpoint marker; it is meant to be linked against `breakpoint-shlib-func.cc`. Role/risks/notes: isolates symbol loading and shared-library breakpoint placement, with no behavioral complexity.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint-shlib-func.cc`
Purpose: main executable for the shared-library function breakpoint test. Symbols/deps: declares `extern int foo();`, calls it, and returns the result. Role/risks/notes: exercises cross-module symbol resolution for `foo`; runtime behavior is intentionally trivial.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/breakpoint.cc`
Purpose: small class hierarchy for conditional breakpoint tests in methods. Symbols/deps: global `g`, class `C1` with `foo()` and looped `bar()`, nested class `C1::Nested`, and a `main()` that touches each path. Role/risks/notes: key stop sites are inside methods and a loop body; logic is minimal so the file mainly supplies member-function debug info.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/bs15503.cc`
Purpose: template/member-function testcase that also exercises `std::string` operations. Symbols/deps: `StringTest<T>` with out-of-line `runTest`/`testFunction`, plus `<string>` and `<iostream>` usage; instantiated as `StringTest<wchar_t>`. Role/risks/notes: useful for stepping through template methods and libstdc++ types; `T` is not semantically used, so template instantiation is mostly for symbol shape.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/call-c-1.c`
Purpose: C-linkage callee used by a C++ caller. Symbols/deps: defines `foo(int)` and wraps it in `extern "C"` when compiled as C++. Role/risks/notes: isolates name mangling/linkage behavior between C and C++.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/call-c.cc`
Purpose: mixed C/C++ call-resolution testcase covering free functions, methods, handles, and varargs. Symbols/deps: `func`, class `Foo`, `typedef Foo *FooHandle`, `extern "C" int foo(int)`, `sum_vararg_int`, and two `vararg_func` overloads. Role/risks/notes: breakpoint is on a member call through a reference-to-pointer; the overload/vararg surface is the real payload, not the runtime math.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/call-method-register.cc`
Purpose: minimal anchor for a method/register-related test. Symbols/deps: only `main()` plus inline asm exporting `main_label`. Role/risks/notes: the label is more important than execution; there is no meaningful program behavior.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/casts.cc`
Purpose: broad casting/layout testcase across single, multiple, and virtual inheritance. Symbols/deps: types `A/B`, `Alpha/Derived/...`, `LeftRight`, `VirtualLeftRight`, `uintptr_t` casts, and multiple `reinterpret_cast`/C-style casts in `main()`. Role/risks/notes: stresses pointer adjustment and cast evaluation; heap objects are leaked intentionally because lifetime is irrelevant.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/casts03.cc`
Purpose: parser-confusion regression around the token `decltype`. Symbols/deps: defines a function literally named `decltype(int x)` and calls it from `main()`. Role/risks/notes: the source is deliberately odd so a debugger/parser must distinguish an identifier from the C++ keyword context.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/chained-calls.cc`
Purpose: chained-call and temporary-object testcase with multiple user types. Symbols/deps: classes `S`, `A`, `B`, `C`, union `U`, helpers like `f/g/p/q/r/makeb/getb`, and operator overloads. Role/risks/notes: covers return-by-value, large aggregates, overloaded operators, and union state; the interesting part is expression shape, not program result.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/class2.cc`
Purpose: dynamic-class/base-layout testcase with destructors and typedef’d anonymous base types. Symbols/deps: `A/B/C`, `Dbase` typedef of an anonymous class with a virtual method, `D`, `empty`, and `refer` keepalive helpers. Role/risks/notes: exercises GNU v3 ABI recursion and dynamic type handling; sentinel pointer values like `(A *) ~0UL` are intentional.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/classes.cc`
Purpose: omnibus C++ debug-info corpus for access control, inheritance, virtual bases, enums, typedefs, static members, and nested types. Symbols/deps: many global objects plus helpers `inheritance1/3`, `enums1`, `use_methods`, `ClassParam`, `Contains_*`, and type-heavy class definitions. Role/risks/notes: this is a data/symbol farm for `classes.exp`; nonportable raw-memory initialization of `g_D`/`g_E` is deliberate and statement order in `enums1` matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cmpd-minsyms.cc`
Purpose: minimal-symbol/completion testcase for templates, operators, and cv-qualified methods. Symbols/deps: template class `GDB<T>` with static methods, templated static `even_harder`, `operator==`, and `a/b/c` cv variants. Role/risks/notes: runtime logic is trivial; the interesting surface is the mangled symbol set.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cold-clone.cc`
Purpose: testcase around clone suppression/cold-clone naming. Symbols/deps: includes `"attributes.h"`, globals `a/b/c`, and `foo`/`bar` marked `used`, `noinline`, and `ATTRIBUTE_NOCLONE`. Role/risks/notes: debugger-facing symbol generation is the target; aborts guard against optimizer/runtime paths that would invalidate assumptions.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/constexpr-field.cc`
Purpose: debug visibility testcase for `static constexpr` data members. Symbols/deps: template `X<T>::f`, non-template `Y::f`, and globals `x`/`y`. Role/risks/notes: no code uses the fields at runtime, so the file relies on emitted debug/type info rather than execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/converts.cc`
Purpose: overload/conversion ranking corpus. Symbols/deps: typedef chain `TA1/TA2/TA3`, enum `my_enum`, many `foo*` overloads over pointers, arrays, bool, integral types, and nulls, plus explicit type-check helpers. Role/risks/notes: intentionally uses aggressive casts and old-compiler compatibility comments; it exists to force specific implicit-conversion cases into symbols and call sites.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cp-relocate.cc`
Purpose: tiny relocation/template-instantiation testcase. Symbols/deps: function template `func<X>(int)` and `caller()` instantiating `func<1>` and `func<2>`. Role/risks/notes: useful for checking symbol names and relocation handling of templated calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cpcompletion.cc`
Purpose: C++ completion testcase spanning inheritance, namespaces, templates, and anonymous structs. Symbols/deps: `Base`, `Foo`, namespace `Test_NS`, and template `baz<S>` with templated constructor `baz<T>`. Role/risks/notes: the constructor naming shape is the key detail; breakpoint is set on `foo1.set_foo(42)`.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cpexprs.cc`
Purpose: large expression-parsing/evaluation corpus. Symbols/deps: template specializations, policy-based templates, overloaded methods/operators/conversion operators in `base`, virtual inheritance in `derived`, and many instantiations in `test_function`. Role/risks/notes: nearly every C++ expression form appears here; runtime work is just enough to keep symbols emitted.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cplabel.cc`
Purpose: testcase for labels inside static and non-static member functions. Symbols/deps: class `foo` with `bar()` and `baz(int)` using `goto` labels annotated in comments. Role/risks/notes: label names and method scoping are the payload; control flow is intentionally repetitive.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cplusfuncs.cc`
Purpose: symbol/demangler coverage for constructors, operators, overloads, and complex function-pointer signatures. Symbols/deps: class `foo` with almost every operator form, overload families `overload1arg`/`overloadargs`, “hairy” typedefs, and demangler marker functions. Role/risks/notes: implementations are mostly stubs; the file is about name generation, not semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cpsizeof.cc`
Purpose: `sizeof` testcase over references, pointers, arrays, classes, unions, and enums. Symbols/deps: `Class`, `Union`, `Enum`, array typedefs, and macro `T(N)` that creates refs/pointers then stores `sizeof` results. Role/risks/notes: verifies debugger parsing of `sizeof` through reference variables rather than type literals.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd.cc`
Purpose: cross-TU template instantiation testcase. Symbols/deps: template `add`, local uses on `unsigned char/int/float`, and external calls to `add1`, `subr2`, `subr3`. Role/risks/notes: integration depends on sibling files; this TU supplies the canonical `add` definition and a marker call site.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd1.cc`
Purpose: second TU that references template `add` without defining it locally. Symbols/deps: forward declaration `template<class T> T add(T,T);` and function `add1()`. Role/risks/notes: useful for testing debugger/template symbol lookup across compilation units.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd2.cc`
Purpose: standalone sibling template testcase. Symbols/deps: defines `add2` and `subr2()` with the same scalar instantiations as `cttiadd.cc`. Role/risks/notes: gives a distinct templated symbol family for cross-TU comparison.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/cttiadd3.cc`
Purpose: third sibling TU with multiple local templates. Symbols/deps: defines `add3`, `add4`, and `subr3()` using both. Role/risks/notes: expands the symbol surface for multiple template families in one CU.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/derivation.cc`
Purpose: inheritance/typedef-shadowing testcase with varied access modes and a virtual-base sub-hierarchy. Symbols/deps: classes `A`..`G`, `Z/ZZ`, namespace `N`, virtual classes `V_*`, and external `foo2()` from `derivation2.cc`. Role/risks/notes: debugger lookup across inherited `value_type` aliases is the main challenge; several classes are intentionally confusing by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/derivation2.cc`
Purpose: companion CU for cross-file symbol lookup in inheritance tests. Symbols/deps: local `A2/D2` and `foo2()` mutating a `D2` instance. Role/risks/notes: duplicates the shape of some types from `derivation.cc` without sharing them, which is useful for CU boundary checks.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/destrprint.cc`
Purpose: destructor-time object printing testcase. Symbols/deps: polymorphic `Base` with a breakpoint in `~Base()`, derived `Derived`, and a stack object in `main()`. Role/risks/notes: no complex behavior; object state during destruction is the point.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/disasm-func-name.cc`
Purpose: disassembly/function-name formatting testcase for methods and free functions. Symbols/deps: class `A` with out-of-line ctor, inline getters/setters, and `process(A*,int)`. Role/risks/notes: symbol names are simple but cover ctor, method, and free-function forms.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/dispcxx.cc`
Purpose: display-expression testcase in C++. Symbols/deps: struct `K` with field `k`, trivial `method()`, and `m2()` with a marked increment line. Role/risks/notes: member state updates are minimal and only serve to create a stable stop point.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/empty-enum.cc`
Purpose: debugger support test for empty enums. Symbols/deps: empty unscoped `enum1`, empty scoped `enum class enum2 : unsigned char`, `breakpt`, and casted calls from `main()`. Role/risks/notes: values are synthetic casts because the enums have no enumerators.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ena-dis-br-range.cc`
Purpose: breakpoint enable/disable-range testcase with multi-location overloads. Symbols/deps: class `foo` with four static `overload` variants and `marker()`. Role/risks/notes: the overloaded symbol set matters more than the empty bodies.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/enum-class.cc`
Purpose: scoped-enum overload-resolution testcase. Symbols/deps: `enum class E1/E2` and overload groups `overload1/2/3` showing legal and illegal implicit matches. Role/risks/notes: `main()` is empty; the value is in the signature matrix.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/eval-reference-type.cc`
Purpose: regression that expression evaluation should accept reference-typed operands. Symbols/deps: anonymous global struct `v_struct` with `int &get()`. Role/risks/notes: assignment through the returned reference is the only meaningful execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/except-multi-location-lib.cc`
Purpose: library-side exception-site testcase. Symbols/deps: `trycatch_lib()` throws and catches `int` locally. Role/risks/notes: meant to pair with `except-multi-location-main.cc` to create multiple similar catch sites.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/except-multi-location-main.cc`
Purpose: executable-side half of a multi-location exception testcase. Symbols/deps: external `trycatch_lib()`, local `trycatch_main()`, and `main()` calling both. Role/risks/notes: creates two exception regions with matching structure across CUs.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/exception.cc`
Purpose: core exception-handling testcase with caught, rethrown, and uncaught exceptions. Symbols/deps: `foo`, `bar` with C linkage declaration/definition, `catcher`, and nested `try` blocks in `main()`. Role/risks/notes: the final `foo(20)` is intentionally uncaught, so abnormal termination is expected.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/exceptprint.cc`
Purpose: exception-payload printing testcase. Symbols/deps: templates `throwit`/`rethrowit`, struct `maude`, and `main()` rethrowing string, int, object, and object-reference cases. Role/risks/notes: catch bodies intentionally ignore payloads so the debugger must recover them from EH state.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/expand-psymtabs-cxx.cc`
Purpose: tiny C++ symbol-expansion fixture. Symbols/deps: only `void method(long)`. Role/risks/notes: minimal source is enough when the test only needs a C++-typed function name.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/expand-sals.cc`
Purpose: source-and-line expansion testcase with multiple matching locations. Symbols/deps: `func()`, `global_x`, class `A` calling `func()` in its ctor, and subclass `B`. Role/risks/notes: `A` and `B` create duplicate line instances without changing the function name, which is the key property.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/extern-c.cc`
Purpose: C-linkage name lookup testcase in C++ source. Symbols/deps: three `extern "C"` functions with breakpoint comments and a `main()` that calls each. Role/risks/notes: useful for verifying unmangled symbol matching and multiple similar names.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/filename.cc`
Purpose: ambiguity testcase between include filenames and identifiers. Symbols/deps: includes `"includefile"`, class `C` with member `includefile`, class `D` with method `includefile()`, and scoped stops in `m()`. Role/risks/notes: name collisions are intentional; the unseen include matters only as a filename token here.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/formatted-ref.cc`
Purpose: reference-argument formatting testcase. Symbols/deps: `Enum1`, `Struct1`, globals `s1/i1/e1`, and `f1(Struct1&, Enum1&, int&)`. Role/risks/notes: the breakpoint is inside `f1`; the test is about pretty-printing bound references, not computation.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/fpointer.cc`
Purpose: function-pointer and overloaded-function-address testcase. Symbols/deps: `foo`, overloaded `bar`, function pointers `p1`..`p4`, and array `p[2]`. Role/risks/notes: old-style `int (*)()` pointer types intentionally erase parameter info for some calls.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/gdb1355.cc`
Purpose: struct-printing regression over many scalar field types. Symbols/deps: `mystruct` and initialized global `s1`. Role/risks/notes: `main()` only references one field to keep debug info emitted; commented-out members document a reduced test surface.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/gdb2384-base.cc`
Purpose: implementation CU for base/derived method-resolution regression. Symbols/deps: includes `gdb2384-base.h`, defines `base::base`, `base::meth`, and `derived::derived`, with `using namespace B;`. Role/risks/notes: namespace `B::x` coexists with member `base::x`, which is likely the lookup edge being exercised.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/gdb2384-base.h`
Purpose: shared declarations for the gdb2384 testcase. Symbols/deps: namespace `B { int x; }`, class `base` with virtual `meth()` and member `x`, and derived class `derived`. Role/risks/notes: this header intentionally introduces same-spelled names in namespace and class scope.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/gdb2384.cc`
Purpose: driver for inherited-method breakpoint testing. Symbols/deps: `derived1 : base`, `derived2 : derived`, global `g`, and two calls to `meth()` with breakpoint comments. Role/risks/notes: the two dynamic/static inheritance paths share the same inherited implementation.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/gdb2495.cc`
Purpose: exception and signal regression testcase in member-function contexts. Symbols/deps: class `SimpleException` with signal raise, throwing, handled-throw, and forwarding methods; global `exceptions`; `<signal.h>` and `<iostream>`. Role/risks/notes: `raise(SIGABRT)` is gated on positive input and avoided in `main()`; the test surface is mostly EH control flow.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/hang.H`
Purpose: forward-declaration/nested-type header for a historical hang regression. Symbols/deps: `A` points to global `struct B` while `C` defines nested `struct B`. Role/risks/notes: the global/nested name collision is intentional.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/hang1.cc`
Purpose: link driver for the hang regression. Symbols/deps: includes `hang.H`, declares `dummy2`/`dummy3`, and returns their sum from `main()`. Role/risks/notes: provides a shared executable around the sibling TUs.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/hang2.cc`
Purpose: defines the global `struct B` referenced in `hang.H`. Symbols/deps: global `var_in_b` and `dummy2()`. Role/risks/notes: pairs with `hang3.cc` to keep the global `B` incomplete in one TU and complete in another.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/hang3.cc`
Purpose: incomplete-type sibling TU for the hang regression. Symbols/deps: `const struct B *const_B_ptr` without defining global `B`, plus `var_in_hang3` and `dummy3()`. Role/risks/notes: stresses incomplete-type handling across CUs.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/impl-this.cc`
Purpose: implicit-`this` and qualified-member-resolution testcase with virtual inheritance and ambiguity. Symbols/deps: template `A/B`, classes `C/BB/CC/Ambig/D`, macro `SUM`, and `D::f()` summing many qualified member paths. Role/risks/notes: commented-out ambiguous expressions document expected failures; the function body is a compact map of name-resolution edge cases.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/incomplete-type-overload.cc`
Purpose: overload/search testcase where some types are incomplete or only partially used. Symbols/deps: `base`, `complete`, `incomplete`, globals `comp/cp/inc/ip`, `foo(base*)`, and asm labels `foo_label`/`main_label`. Role/risks/notes: labels give stable probe points; most of the value is in type names and pointer globals.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-dlopen-lib.cc`
Purpose: empty library translation unit for a `dlopen`-related debugger test. Symbols/deps: none visible. Role/risks/notes: build artifact presence matters more than source content.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-dlopen.cc`
Purpose: inferior-call testcase around `dlopen`/`dlclose`. Symbols/deps: `<dlfcn.h>`, `openlib(const char *)`, and a dummy call from `main()`. Role/risks/notes: `openlib(NULL)` is only there to force code emission; the test is about calling the helper under debugger control.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-nodebug-lib.c`
Purpose: nodebug library callee for inferior-call tests. Symbols/deps: single `foo(void)` returning 1. Role/risks/notes: intentionally tiny so the distinction is “symbol without debug info”.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/infcall-nodebug-main.c`
Purpose: executable counterpart for calling into a no-debug library. Symbols/deps: declares external `foo(void)` but does not call it. Role/risks/notes: debugger is expected to initiate the call, not the program.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/iostream.cc`
Purpose: minimal iostream/RTTI anchor. Symbols/deps: `<iostream>` and a write to `std::cerr`. Role/risks/notes: this exists mostly to ensure standard-library stream types are present.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/koenig.cc`
Purpose: extensive ADL/Koenig-lookup testcase. Symbols/deps: many namespaces (`A`..`P`), overloads, operators, aliases, unions, member operators, and a marker in `R::rbar()`. Role/risks/notes: commented-out calls show intentionally illegal/ambiguous cases; the file is almost entirely about lookup rules.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/local-static.c`
Purpose: local-static-variable testcase across free functions, inline functions, methods, cv-qualified methods, and templates, shared between C and C++. Symbols/deps: macro `DEF_STATICS`, keepalive helpers, optional C++ classes `S` and `S2<T>`, and repeated calls in `main()`. Role/risks/notes: macro repetition is deliberate so each scope gets distinct local statics.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/local-static.cc`
Purpose: C++ build wrapper for `local-static.c`. Symbols/deps: includes the `.c` file directly. Role/risks/notes: no independent logic; its value is that inclusion flips on the `__cplusplus` paths.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/local.cc`
Purpose: local-class and nested-local-class debug-info testcase. Symbols/deps: local class `Local` inside `foobar`, block-local `InnerLocal` and nested `NestedInnerLocal` in `main()`, plus markers. Role/risks/notes: runtime behavior is simple; the interesting artifacts are the scoped type names.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/m-data.cc`
Purpose: member-data and shadowing testcase. Symbols/deps: enum `region`, classes/templates `gnu_obj_1/2/3`, global `shadow`, and class `C` with private member also named `shadow`. Role/risks/notes: protected typedef `antiquities` and shadowed names are the important lookup targets.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/m-static.cc`
Purpose: static-member and local-static testcase, including template statics. Symbols/deps: `gnu_obj_1/2/3`, `single_constructor`, include of `m-static.h`, out-of-class static definitions, and explicit template instantiations. Role/risks/notes: symbol emission for static members across templates/TUs is the point.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/m-static.h`
Purpose: declaration header for additional static-member coverage. Symbols/deps: class `gnu_obj_4` with several `static const` members and one regular field `dummy`. Role/risks/notes: some members are declared only here, with out-of-class definitions split across CUs.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/m-static1.cc`
Purpose: companion TU providing `gnu_obj_4::elsewhere`. Symbols/deps: includes `m-static.h` and defines one static const int. Role/risks/notes: intentionally sparse; split definition is the test condition.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/main.cc`
Purpose: minimal C++ executable. Symbols/deps: only `main(void)`. Role/risks/notes: suitable as a placeholder when a test only needs a program boundary.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/many-args.cc`
Purpose: calling-convention stress test with many by-value aggregate arguments. Symbols/deps: vector type `v4si`, struct `ss` with static vector field and `operator==`, global `ref_val`, and `check_val` taking 40 `ss` parameters. Role/risks/notes: ideal for debugger argument reconstruction; the static vector field also introduces alignment/ABI detail.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-ctor.cc`
Purpose: multiple-breakpoint-location testcase in constructors, including virtual-base construction variants. Symbols/deps: `Base`, `Derived`, `DeeplyDerived`, and a deliberately split assignment line in `Derived::Derived(int)`. Role/risks/notes: comments document the expected breakpoint sensitivity on multi-line statements.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-inline.h`
Purpose: shared header creating duplicate static-function definitions across TUs. Symbols/deps: static `foo(int)` and `multi_line_foo(int)` with breakpoint comments, plus `afn`/`bfn` declarations. Role/risks/notes: the functions are not truly `inline`, but the effect is multiple same-file:line locations.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-inline1.cc`
Purpose: first TU consuming `mb-inline.h`. Symbols/deps: defines `afn()` and `main()` calling `afn()` and `bfn()`. Role/risks/notes: contributes one set of line locations for the static helpers.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-inline2.cc`
Purpose: second TU consuming `mb-inline.h`. Symbols/deps: defines `bfn()`. Role/risks/notes: creates the additional matching locations needed for multi-breakpoint tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/mb-templates.cc`
Purpose: template-instantiation analogue of the multi-breakpoint test. Symbols/deps: templates `foo(T)` and `multi_line_foo(T)` with several `int`/`double` instantiations. Role/risks/notes: multiple instantiations generate multiple logical breakpoint targets from one source line.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/member-name.cc`
Purpose: static-member name lookup testcase. Symbols/deps: `B::b`, `C::x`, `C::inner::z`, templated `Templ<T>::y`, and breakpoint comments in `C` ctor, `C::m`, and `Templ<T>::m`. Role/risks/notes: focuses on qualified access through nested and templated scopes.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/member-ptr.cc`
Purpose: comprehensive pointer-to-member testcase, including data members, member functions, virtual dispatch, and multiple inheritance. Symbols/deps: classes `A/B/Padding/Base/Left/Right/Diamond`, typedefs `PMF/PMI`, global/member function pointers, and many casts in `main()`. Role/risks/notes: pointer adjustment and representation are the real targets; several casts are intentionally non-portable.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/meth-typedefs.cc`
Purpose: overload/type-printing testcase with dense typedef aliasing and incomplete types. Symbols/deps: many typedefs (`my_type`, `fptr*`, `anon_*`), namespace/class overloads in `A` and `B`, templates, and `test_incomplete` overloads. Role/risks/notes: useful for checking whether the debugger preserves typedef spellings and distinguishes incomplete-type overloads.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/method-call-in-c.cc`
Purpose: testcase for calling C++ methods/operators from a C-language expression context in GDB. Symbols/deps: `baz_type`, `foo_type::func`, `operator+=`, `static_method`, and `global_var`. Role/risks/notes: the program performs each call once so symbols and call ABI are present.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/method-ref-return.cc`
Purpose: regression for accessing members and methods through a returned reference. Symbols/deps: `foo`, `bar::get_foo() -> const foo&`, and a breakpoint on `ref.m_a`. Role/risks/notes: simple but directly targets reference semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/method.cc`
Purpose: method-call testcase with cv-qualified methods plus a constructor/method regression (`funk`). Symbols/deps: class `A` with `foo/bar/baz/qux`, class `funk` with ctor and `getFunky`, and a small `main()`. Role/risks/notes: covers const, volatile, and const volatile method signatures.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/method2.cc`
Purpose: tiny overloaded-method symbol corpus. Symbols/deps: `A::method()` overloads for no args, `int`, and `A*`. Role/risks/notes: there is no runtime exercise; the out-of-line definitions are enough for lookup tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/minsym-fallback-main.cc`
Purpose: driver for minimal-symbol fallback lookup. Symbols/deps: includes `minsym-fallback.h`, defines global `C c`, and calls `c.f()` plus `c()`. Role/risks/notes: the same class supplies both a static method and call operator, which is useful for fallback resolution.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/minsym-fallback.cc`
Purpose: implementation TU for fallback symbols. Symbols/deps: defines `C::f()` and `C::operator()()`. Role/risks/notes: bodies are empty because only symbol presence matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/minsym-fallback.h`
Purpose: shared declarations for the fallback test. Symbols/deps: class `C` with static `f()` and `operator()()`. Role/risks/notes: intentionally minimal API.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/misc.cc`
Purpose: broad C++ type/layout/debug-info corpus similar to `classes.cc` but smaller. Symbols/deps: basic types, references, access control, inheritance, virtual bases, enums, statics, and helper functions like `inheritance1/3` and `use_methods`. Role/risks/notes: nonportable raw-memory initialization is deliberate; this is mostly a symbol farm.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namelessclass.S`
Purpose: pre-generated assembly/DWARF fixture for a lambda/nameless-class regression. Symbols/deps: contains machine code and DWARF entries for `A`, `A::doit`, templated `fudge`, and the lambda call operator. Role/risks/notes: compiler independence is the main benefit; study should focus on emitted names/line tables, not handwritten logic.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namelessclass.cc`
Purpose: source counterpart of `namelessclass.S`, kept for readability. Symbols/deps: class `A`, templated `fudge`, lambda capturing `this`, and `main()`. Role/risks/notes: the comment explicitly says this file is not compiled by the test suite.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namespace-enum-main.cc`
Purpose: companion TU for namespace/enum visibility tests. Symbols/deps: `namespace foo { int aglobal = 0; }` and trivial `main()`. Role/risks/notes: provides a namespace-scope global in a separate CU.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namespace-enum.cc`
Purpose: enum/namespace symbol testcase. Symbols/deps: global enum `A`, variable `a`, and namespaced enum `foo::B` with variable `b`. Role/risks/notes: the interesting part is where the enums live, not execution.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namespace-nested-import.cc`
Purpose: nested namespace import testcase. Symbols/deps: `A::B::C::x` and `main()` with `using namespace A::B` then `return C::x`. Role/risks/notes: concise example of imported outer scope plus qualified inner access.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namespace.cc`
Purpose: comprehensive namespace lookup corpus. Symbols/deps: namespaces `AAA/BBB/C/...`, anonymous namespaces, classes, enums, `using namespace`, local markers, and external `ensureOtherRefs()`. Role/risks/notes: many commented expressions encode intended legal/illegal lookups; cross-file integration with `namespace1.cc` is essential.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/namespace1.cc`
Purpose: companion CU for `namespace.cc` with additional namespaced types, constants, and anonymous-namespace vars. Symbols/deps: `C::OtherFileClass`, `ensureOtherRefs()`, `cOtherFile*` typedefs/constants, and file-scope `XOtherFile`. Role/risks/notes: designed to force cross-CU namespace and anonymous-namespace resolution.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nested-class-func-class.cc`
Purpose: nested-class-in-function and nested-class-in-method testcase. Symbols/deps: `foo()` defines local `F1`, whose `vvv()` defines local `F2`; two breakpoint comments mark both scopes. Role/risks/notes: good for studying debugger naming of deeply local types.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nested-types.cc`
Purpose: generated stress test for deeply nested structs, enums, and unions. Symbols/deps: giant tree `S10` with nested `S11`..`S59` and corresponding `E*`/`U*` types, all instantiated in `main()`. Role/risks/notes: no logic beyond construction; depth and naming are the payload.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nextoverthrow.cc`
Purpose: stepping/next/until/finish behavior testcase across exceptions. Symbols/deps: `NextOverThrowDerivates` methods that throw, catch, rethrow, or defer handling, helper `dummy()`, and a `main()` organized into labeled scenarios. Role/risks/notes: comments document expected debugger stop points and are semantically important.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/non-trivial-retval.cc`
Purpose: non-trivial return-value ABI testcase. Symbols/deps: classes `A/B/B1/C/E/F` chosen for copy-ctor, virtual, virtual-base, or destructor properties, functions `f1/f2/f22/f3/f4/f5`, and breakpoint helper `breakpt()`. Role/risks/notes: each type probes a different “returned by hidden reference or not” boundary.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/noparam.cc`
Purpose: parameterless static-method testcase. Symbols/deps: class `C` with `static void m()`. Role/risks/notes: deliberately tiny to isolate parsing of empty parameter lists.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsalias.cc`
Purpose: placeholder executable for a namespace-alias-related test. Symbols/deps: only `main()`. Role/risks/notes: visible source contributes no alias definitions, so any substantive test behavior must come from external setup rather than this file.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsdecl.cc`
Purpose: large `using`-declaration/import testcase. Symbols/deps: globals `a`..`z`, namespace `A` importing each with `using ::name`, then file-scope `using A::name` and `using namespace A`. Role/risks/notes: built to stress duplicate visibility and declaration chains.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsimport.cc`
Purpose: namespace-import testcase including anonymous namespaces. Symbols/deps: named namespace `A`, unnamed namespaces at two levels, and `main()` touching imported names `x`, `xx`, and `xxx`. Role/risks/notes: checks that imported names from anonymous scopes behave as expected.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsnested.cc`
Purpose: nested namespace-using testcase. Symbols/deps: `A::B::ab`, `C::D::second()` with `using namespace A::B`, and `C::first()`. Role/risks/notes: simple chain showing imported name use from a sibling namespace.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsnoimports.cc`
Purpose: control testcase for namespace lookup without `using`. Symbols/deps: nested namespaces `A::B::C` and fully qualified references throughout. Role/risks/notes: useful baseline against the import-heavy namespace tests.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsrecurs.cc`
Purpose: recursive/self-import namespace testcase. Symbols/deps: chained `using namespace` through `A/B/C`, self-using `namespace D`, nested unnamed namespaces, and aliases `FE/GF`. Role/risks/notes: intentionally odd constructions like `using namespace D;` inside `D` are the point.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsstress.cc`
Purpose: namespace search stress test. Symbols/deps: namespaces `A` through `Z`, each with `x`, then `main()` imports all. Role/risks/notes: runtime is irrelevant; ambiguity/performance pressure is what matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/nsusing.cc`
Purpose: layered testcase for `using namespace`, aliases, using-declarations, and nested-scope visibility. Symbols/deps: namespaces `A`..`N`, marker functions `marker1`..`marker10`, and incremental scope changes. Role/risks/notes: each marker introduces a specific visibility rule; comments mark intended stop points.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/operator.cc`
Purpose: operator lookup testcase across global scope, namespaces, anonymous namespaces, imports, and member operators. Symbols/deps: classes `A`..`L`, numerous `operator==` overloads, `G::operator==`, and `main()` invoking each pattern. Role/risks/notes: emphasizes ADL and visibility interactions more than operator semantics.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/oranking.cc`
Purpose: overload-ranking regression suite. Symbols/deps: many overload families (`foo1`..`foo15`), classes with conversion operators, inheritance ladders, templates, and helper `dummy()` to pull in `malloc/free`. Role/risks/notes: comments explain the exact ranking rule each block is meant to trigger.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/overload-const.cc`
Purpose: regression for static method lookup with `const`-qualified value parameter. Symbols/deps: `myclass::func(const int)`. Role/risks/notes: only the signature shape matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/overload.cc`
Purpose: broad overload-resolution testcase with member, static, namespace, and inheritance-based dispatch. Symbols/deps: class `foo`, namespace `N`, class `K`, free overloads `overloadNamespace`, and inheritance helpers `bar/bar2`. Role/risks/notes: most bodies are trivial; the file is designed to populate many overload sets and call sites.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ovldbreak.cc`
Purpose: breakpoint-selection testcase over overloaded member functions. Symbols/deps: class `foo` with many `overload1arg` and `overloadargs` variants, `main()` calling each, and comments labeling implementations. Role/risks/notes: especially useful when a debugger must bind a breakpoint to one exact overload.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ovsrch.h`
Purpose: shared declaration surface for overload-search tests. Symbols/deps: `A::outer` and `A::B::inner` each declare `foo` and `hibob` overloads plus `outer::func()`. Role/risks/notes: definitions are intentionally split across sibling TUs.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ovsrch1.cc`
Purpose: driver TU for overload-search tests. Symbols/deps: includes `ovsrch.h`, defines `A::stop_here` and `A::B::stop_here_too`, uses `using namespace A`, allocates `outer`, and calls `p->foo()`. Role/risks/notes: sets up namespace context and call sites.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ovsrch2.cc`
Purpose: one slice of split overload definitions. Symbols/deps: defines `A::outer::foo(void) const` and `A::B::inner::foo(void) const`. Role/risks/notes: symbol separation by TU is part of the test.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ovsrch3.cc`
Purpose: second slice of split overload definitions. Symbols/deps: defines `foo(int)` and `hibob(int)` for both `outer` and `inner`. Role/risks/notes: complements `ovsrch2.cc`/`ovsrch4.cc` to form full overload sets.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ovsrch4.cc`
Purpose: third slice of split overload definitions. Symbols/deps: defines `foo(char *)` and `hibob(char *)` for both classes. Role/risks/notes: completes the overload matrix used by the search test.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/paramless.cc`
Purpose: template-breakpoint testcase involving default template arguments. Symbols/deps: `outer<T>::fn<Q=int>` and `toplev<T=int>`, with explicit and implicit instantiations in `main()`. Role/risks/notes: useful for matching template functions where parameter lists and template-arg lists may be omitted.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/paren-type.cc`
Purpose: parser regression for types inside parentheses in function notation. Symbols/deps: `C::f(short)` and a single call from `main()`. Role/risks/notes: tiny by design.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/parse-lang.cc`
Purpose: language-parser testcase for basic C++ constructs. Symbols/deps: class `C` with field `v` and method `m()`, `marker()`, and aggregate initialization `C c = { 42 };`. Role/risks/notes: combines a C-like initializer with C++ member access to force correct language mode.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pass-by-ref-2.cc`
Purpose: extensive ABI classification testcase for pass-by-value vs pass-by-reference in debugger calls. Symbols/deps: many classes chosen for copy ctor, move ctor, deleted dtor, slicing, arrays, and virtual dispatch, plus `cbv*` functions and global instances. Role/risks/notes: comments document which calls are legal/illegal; it is a concentrated survey of “trivial enough to pass by value?” edge cases.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pointer-to-member.cc`
Purpose: tiny inherited pointer-to-data-member testcase. Symbols/deps: `A::i`, `B : A`, `B::j`, and global `int B::*ptm = &B::i`. Role/risks/notes: focuses on pointing at an inherited non-static member through the derived type.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr-1023.cc`
Purpose: overload regression on `short int` vs `int` member methods. Symbols/deps: `myClass::performUnblocking(short int)` and `performBlocking(int)`. Role/risks/notes: the source is minimal because only overload identity matters.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr-1210.cc`
Purpose: layout/debug-info regression involving virtual inheritance in a member subobject. Symbols/deps: `B : virtual A` and `C` containing protected `B myB`. Role/risks/notes: constructing `C` is enough to emit the relevant layout.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr-574.cc`
Purpose: historical regression for printing a derived object with a vtable and static member. Symbols/deps: `A` with virtual `foo()` and field `a`, `B : A` with static `b`, and heap allocation in `main()`. Role/risks/notes: no methods beyond `foo()` are needed; object layout is the target.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr10687.cc`
Purpose: static-array-of-class-member regression. Symbols/deps: class `vec2` with private `_v[2]` and static arrays `axis[2]` and `axis6[6]`. Role/risks/notes: out-of-line initialization is the key emitted data.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr10728-x.cc`
Purpose: driver for incomplete-type pointer return regression. Symbols/deps: includes `pr10728-x.h`, calls `y()` to initialize `X x`, and marks a return line. Role/risks/notes: depends on `pr10728-y.cc` for the actual factory.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr10728-x.h`
Purpose: shared header for the incomplete-type pointer return test. Symbols/deps: forward declaration `struct Y`, struct `X` holding two `Y*`, and declaration `X y();`. Role/risks/notes: this keeps `Y` incomplete where `X` is declared.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr10728-y.cc`
Purpose: implementation CU completing `Y` and producing an `X`. Symbols/deps: defines `struct Y`, `X y()`, and a static `Y yy`. Role/risks/notes: pointer arithmetic `xx.y2 = xx.y1 + 1` is intentional so the returned pointers are distinct.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr12028.cc`
Purpose: namespace-scoped overload resolution regression with inheritance. Symbols/deps: `A`, `B`, `C : B`, and `D::foo(A)` / `D::foo(C)`. Role/risks/notes: `B` intentionally has no matching overload to keep the set asymmetric.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr17132.cc`
Purpose: smart-pointer `operator->` regression. Symbols/deps: template `smart_ptr<T>`, class `A` with virtual `func()`, and `main()` returning `a->func()`. Role/risks/notes: a raw `A *a_ptr = 0;` is present but unused; the key is chained member access through the wrapper.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr17494.cc`
Purpose: pointer-to-member-function and pointer-to-member-data regression. Symbols/deps: free `func`, class `A` with field `a`, function-pointer member `f`, methods `geta/adda`, and `m1/m2` member-function pointers in `main()`. Role/risks/notes: also exercises a pointer-to-member of a data member whose type is itself a function pointer.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr9067.cc`
Purpose: recursive static-member/type-definition regression. Symbols/deps: `A` with static `B b`, `B` containing `A a`, plus global `B b`. Role/risks/notes: the mutually referential layout is the payload; execution is irrelevant.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr9167.cc`
Purpose: recursion-resistant template/static-member regression. Symbols/deps: `ATB<DATA>`, template `A<DATA,DerivedType>` with static `DEFAULT_INSTANCE`, and derived class `B`. Role/risks/notes: the CRTP-like static member can trigger recursive pretty-print/type expansion bugs.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pr9631.cc`
Purpose: layout/debug-info regression with virtual and empty bases. Symbols/deps: `foo::vbase` with virtual dtor, `empty_base`, and `bar : foo::vbase, virtual empty_base`. Role/risks/notes: simple construction is enough to expose the inheritance shape.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pretty-print.cc`
Purpose: handcrafted fake-`std::string` ABI surface for pretty-printer tests. Symbols/deps: minimal `std` namespace with `allocator`, `allocator_traits`, `basic_string`, `__alloc_traits`, global `bar[]`, and `std::string foo = bar`. Role/risks/notes: this avoids depending on real libstdc++; the class layout is intentionally just enough for the printer.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/pretty-print.py`
Purpose: GDB-side type-printer registration for the fake `std::string` testcase. Symbols/deps: `FilteringTypePrinter`, nested recognizer, `add_one_type_printer`, and `register_type_printers`. Role/risks/notes: matching is mostly tag-string based, with a special case stripping `__cxx11::`, so tag spelling is important.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/print-global-stub.cc`
Purpose: global-object printing testcase with constructor/destructor declarations. Symbols/deps: polymorphic `S`, global `S s(5)`, and trivial `main()`. Role/risks/notes: ctor/dtor definitions are not visible here, so this TU mainly contributes the global object and type shape.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/print-method-args.cc`
Purpose: simple constructor/destructor/member-state testcase for method-argument printing. Symbols/deps: class `A` with field `a`, ctor, dtor, and `main()` returning `a.a`. Role/risks/notes: the implicit `this` in ctor/dtor is likely the real target.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/printmethod.cc`
Purpose: method-value printing testcase on a live object. Symbols/deps: class `A` with virtual `virt()` and nonvirtual `nonvirt()`, heap allocation in `main()`. Role/risks/notes: both method kinds are present so a debugger can print/inspect each representation.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/psmang1.cc`
Purpose: partial-symbol mangling/hash-lookup regression, first CU. Symbols/deps: local definition of `struct s`, `s::method1`, `main()` calling `method1` and `method2`, and a huge set of globals to force nontrivial symtab hashing. Role/risks/notes: comments explain why the struct must not be moved to a header.

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/psmang2.cc`
Purpose: companion CU for the partial-symbol mangling regression. Symbols/deps: local definition of `struct s`, implementation of `s::method2()` using `printf`, and another huge global set. Role/risks/notes: matching-but-separate struct definitions across CUs are intentional for symbol-table lookup behavior.
