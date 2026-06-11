## `sources/llvm-project/clang/test/SemaCXX/dllimport.cpp`
- Purpose: exhaustive `SemaCXX` coverage for `__declspec(dllimport)` / `__attribute__((dllimport))` across variables, functions, templates, members, classes, lambdas, and DLL-attribute propagation.
- Important configuration: many `// RUN:` variants cover MS ABI, MinGW/Cygwin GNU mode, Itanium Windows, PS4/PS5, plus `-fms-extensions` or `-fdeclspec`, multiple language modes, and `-Wunsupported-dll-base-class-template`. Conditional expectations pivot on `MS`, `GNU`, `WI`, `PS`.
- Important symbols: marker types like `ImplicitInst_Imported`, `ExplicitSpec_*`; large families such as `ImportedVarTmpl`, `importedFuncTmpl`, `ImportMembers`, `ImportClassTmplMembers`, `CTMR`, `ImportClsTmplMemTmpl`, and derived-template cases like `DerivedFromTemplate*`.
- Dependencies/integration: this is tightly coupled to Clang’s attribute parsing, redeclaration merging, linkage checks, inline-function special cases, template instantiation/import propagation, and ABI-specific behavior for member/class import/export rules.
- Risks: highly expectation-dense and platform-conditional; semantic changes in redeclaration rules, inline handling, class-template propagation, or diagnostics can break many unrelated assertions. Some `FIXME` / `PR21406` comments mark known mismatches or intentionally unstable behavior.
- Study notes: read by semantic domain rather than top-to-bottom: invalid placements, globals, variable templates, functions, function templates, members, class templates, inheritance propagation, then lambda restrictions.

## `sources/llvm-project/clang/test/SemaCXX/do-while-scope.cpp`
- Purpose: regression test for scope handling in `do` statements where the loop body is a declaration statement.
- Important configuration: single `-verify` run with `expected-no-diagnostics`.
- Important symbols: `test()` declares outer `int x;` and inner `do int x; while (1);`.
- Dependencies/integration: exercises parser + scope management in statement semantics, specifically whether the declaration inside the `do` body creates a distinct scope.
- Risks/study notes: tiny but valuable regression test; if statement-scoping rules change, this catches accidental shadowing diagnostics or parse failures.

## `sources/llvm-project/clang/test/SemaCXX/dr1301.cpp`
- Purpose: tests Clang’s implementation of CWG DR1301-style rules around temporary member access like `A().n` and whether default construction is viable, deleted, implicit, inaccessible, or union-deleted.
- Important configuration: `-std=c++11 -verify`.
- Important symbols: structs `A`..`K`, with cases for missing constructors, deleted constructors, implicitly-deleted defaults through members, private constructors, trivial vs non-trivial unions, and virtual members.
- Dependencies/integration: hits overload resolution, default constructor synthesis, deleted-function diagnostics, access control, union special member rules, and member access on prvalues.
- Risks: diagnostics are sensitive to constructor candidate notes and implicit-deletion reasoning; small semantic shifts in special member generation can reorder or alter notes.
- Study notes: compare `E/F/J` “ok” cases against `B/C/D/G/H/I/K` failing cases to see the boundary between valid prvalue member access and invalid default construction.

## `sources/llvm-project/clang/test/SemaCXX/dynamic-cast.cpp`
- Purpose: validates semantic rules for `dynamic_cast` target/source categories, completeness, polymorphism, accessibility, and ambiguous base paths.
- Important configuration: plain `-verify`.
- Important symbols: inheritance graph `A/B/C`, private base `D`, diamond-ish `F`, forward-declared `Incomplete`, polymorphic `Poly` and `PolyDerived`.
- Dependencies/integration: covers semantic checking before runtime support matters: pointer vs reference targets, class completeness, base accessibility/ambiguity analysis, and source polymorphism requirements.
- Risks: ambiguous-base diagnostic text is path-specific (`F -> B -> A`, `F -> E -> A`), so AST/base-path formatting changes can break expectations.
- Study notes: the file cleanly separates “shape” errors (`ptr -> nonptr`, incomplete, non-class) from hierarchy errors (ambiguous/inaccessible) and runtime-check-enabled cases (polymorphic down/cross casts).

## `sources/llvm-project/clang/test/SemaCXX/elaborated-type-specifier.cpp`
- Purpose: tests how elaborated type specifiers (`struct S`, `class X`) inject or refer to declarations across scopes, including namespaces, member declarations, and friend-template conflicts.
- Important configuration: `-verify`.
- Important symbols: `S1` with nested anonymous union introducing `S2`/`S3`; `NS::X::test_elab2(struct S4*)`; local `struct S5`; `test5::A::B`; `test6::C/B`.
- Dependencies/integration: exercises name injection, scope lookup, namespace qualification, local-parameter scope, attribute attachment on elaborated types, and conflict detection with existing templates.
- Risks: several checks depend on subtle scope identity, especially two different `struct S5` and global `struct S4` vs `NS::S4`; diagnostic wording can shift with lookup changes.
- Study notes: this is a good map of where elaborated specifiers create forward declarations versus where they must resolve an existing type.

## `sources/llvm-project/clang/test/SemaCXX/embed-init-list.cpp`
- Purpose: ensures `#embed` content can participate in C++ initializer-list and aggregate initialization contexts without diagnostics.
- Important configuration: `-Wno-c23-extensions`, `expected-no-diagnostics`; uses `#embed __FILE__`.
- Important symbols: minimal `std::initializer_list`, template `S<T>`, specialization `S<char>`, `S1`, `to_array`, `tfn`.
- Dependencies/integration: ties preprocessor `#embed` expansion to parser/semantic handling of braced initializers, template deduction, `initializer_list`, arrays, and `constexpr` object formation.
- Risks: depends on exact embedding behavior of the source file bytes; failures are likely to reflect frontend integration bugs between preprocessing and initializer parsing rather than C++ semantics alone.
- Study notes: the same embedded payload is threaded through direct-list-init, copy-init, explicit `initializer_list`, array forwarding, and template argument matching.

## `sources/llvm-project/clang/test/SemaCXX/empty-class-layout.cpp`
- Purpose: verifies empty-base optimization and object layout rules in a range of inheritance/field arrangements.
- Important configuration: `x86_64-unknown-unknown`, `-Wno-inaccessible-base`, `expected-no-diagnostics`; `SA` macro encodes size assertions as array bounds.
- Important symbols: namespaces `Test0`..`Test8`, many `Empty`/`A`/`B`/`C` variants, virtual inheritance cases, recursive `Derived<N>`, and sugar/array overlap case in `Test8`.
- Dependencies/integration: targets AST record layout computation, especially distinct subobject placement, virtual base effects, empty-field overlap restrictions, and typedef sugar preservation.
- Risks: ABI/layout-sensitive; even intentional layout algorithm changes need coordinated test updates. Some checks depend on not colocating empty subobjects at offset 0.
- Study notes: `Test1`–`Test8` each isolate a specific layout pitfall; `Test8` is notable for checking that typedef “sugar” does not confuse empty-array element reasoning.

## `sources/llvm-project/clang/test/SemaCXX/enable_if-nested-call-with-valuedependent-param.cpp`
- Purpose: crash regression for `enable_if` constant-evaluation/substitution with nested calls and value-dependent arguments.
- Important configuration: `-std=c++14`, no `-verify` expectations because success is “does not crash”.
- Important symbols: `kaboom` with unconditional `enable_if(true, "")`, `A::foo()`, template `B<int>::bar()` calling `kaboom(kaboom(0.0,1.0), f.foo())`.
- Dependencies/integration: specifically exercises `CheckEnableIf`, `EvaluateWithSubstitution`, and `ExprConstant` temporary/parameter-slot bookkeeping during nested evaluation.
- Risks: easy to overlook because semantically trivial; the value is in preserving evaluator invariants when bailing out of partially-dependent expressions.
- Study notes: the comment block is the key artifact here; it documents the failing evaluator state machine much better than the code alone.

## `sources/llvm-project/clang/test/SemaCXX/enable_if.cpp`
- Purpose: broad semantic test suite for Clang’s `__attribute__((enable_if(...)))` on functions, methods, constructors, conversions, templates, function pointers, casts, constant contexts, defaults, and overload resolution.
- Important configuration: runs in C++11 and C++20 (`-std=c++2a`) with `-verify`.
- Important symbols: central type `X` with multiple `enable_if`-guarded members/conversions; many namespaces (`FnPtrs`, `casting`, `dependent`, `variadic`, `PR27122`, `PR31934`, `DefaultArgs`, etc.) isolate prior bugs and edge cases.
- Dependencies/integration: touches overload viability, constant evaluation, template instantiation, diagnostics for disabled candidates, taking function addresses, reinterpret/C-style casts, default arguments, incomplete types, and dependent expressions.
- Risks: very diagnostic-heavy, with lots of note locations and ambiguity/no-candidate distinctions. Changes in overload candidate ranking or address-of-overload diagnostics can ripple widely.
- Study notes: the file doubles as a spec for Clang-specific `enable_if` behavior; read it by scenario groups rather than linearly.

## `sources/llvm-project/clang/test/SemaCXX/enum-attr.cpp`
- Purpose: tests enum attributes `enum_extensibility(open|closed)` and `flag_enum`, especially their effect on switch diagnostics.
- Important configuration: `-Wassign-enum -Wswitch-enum -Wcovered-switch-default -std=c++11`.
- Important symbols: six enum variants (`Enum`, `EnumClosed`, `EnumOpen`, `EnumFlag`, `EnumFlagClosed`, `EnumFlagOpen`) and `test()`.
- Dependencies/integration: relies on semantic analysis of enum metadata flowing into switch exhaustiveness and “case value not in enumerated type” warnings.
- Risks: diagnostics differ intentionally between open/closed and flag/non-flag enums; any warning-policy changes here affect IDE/static-analysis behavior too.
- Study notes: closed enums still warn on uncovered enumerators; open enums suppress some out-of-range case warnings, and `flag_enum` relaxes certain bitmask cases like `9`.

## `sources/llvm-project/clang/test/SemaCXX/enum-bitfield.cpp`
- Purpose: validates enum declarations versus bit-field syntax, underlying-type legality, and promotion behavior for enum bit-fields.
- Important configuration: `-pedantic -std=c++11 -triple x86_64-apple-darwin`.
- Important symbols: malformed members in `X`/`Y`, `pr18587::D`, `WithUnderlying` and `WithUnderlyingBitfield`, overload set `want_unsigned`.
- Dependencies/integration: exercises parsing ambiguities between enum declarations and anonymous bit-fields, type checking of fixed underlying types, and integer promotion for enum bit-field loads.
- Risks: parser recovery around `enum E : 1;` / `enum E : int(2);` is delicate; promotion behavior check at the end guards ABI-visible typing of bit-field expressions.
- Study notes: the last `want_unsigned(wu.wu)` is the semantic anchor proving the bit-field promotes as unsigned, not `int`.

## `sources/llvm-project/clang/test/SemaCXX/enum-increment.cpp`
- Purpose: verifies that built-in increment/decrement is rejected for enums unless overloaded operators are supplied.
- Important configuration: plain `-verify`.
- Important symbols: unscoped enums `A` and `B`; custom `operator++` overloads for `B`.
- Dependencies/integration: covers unary operator semantic rules and overload resolution fallback from built-in rejection to user-defined operator acceptance.
- Risks/study notes: minimal but useful distinction between plain enum prohibition (`A`) and explicitly enabled behavior (`B`) via operators.

## `sources/llvm-project/clang/test/SemaCXX/enum-scoped.cpp`
- Purpose: large regression suite for scoped enums (`enum class` / `enum struct`), fixed underlying types, forward declarations, redeclarations, specialization, expressions, and diagnostics across C++11/17/20.
- Important configuration: three runs with different standards and split expectations (`expected`, `cxx11-17`) on `x86_64-apple-darwin`.
- Important symbols: `E1`..`E7`, many namespaces (`N2764`, `PR18044`, `test8`..`test12`, `GH147736`, `GH24265`) each targeting a language rule or regression.
- Dependencies/integration: spans parser, enum type system, implicit conversion rules, overload/operator checking, friend syntax, forward declaration semantics, template member enums, constant evaluation, and diagnostic notes.
- Risks: broad and version-sensitive; C++20 using-declaration behavior and fixed-underlying-type redeclaration rules are especially easy to regress.
- Study notes: this file is effectively the comprehensive semantic contract for scoped-enum behavior in Clang.

## `sources/llvm-project/clang/test/SemaCXX/enum-unscoped-nonexistent.cpp`
- Purpose: tests name lookup for member enumerators in templates when explicit specializations may or may not define a given enumerator.
- Important configuration: `-std=c++11 -verify`.
- Important symbols: `Base::a`, template `S<T>::E`, explicit specializations for `char`, `short`, `int`, methods `f`, `g`, `h`.
- Dependencies/integration: combines current-instantiation lookup, non-dependent base lookup, specialization-dependent enum members, constant evaluation, and delayed template diagnostics.
- Risks: subtle lookup timing: `a` must resolve to base member, while `b` is type-dependent and can fail only on instantiation. Easy area for premature or missing diagnostics.
- Study notes: `f()` and `g()` intentionally contrast non-dependent base lookup against dependent current-instantiation lookup.

## `sources/llvm-project/clang/test/SemaCXX/enum.cpp`
- Purpose: legacy/general enum semantics suite for C++98 and C++11, including redeclarations, forward references, enumerator type selection, constant-expression failures, and malformed definitions.
- Important configuration: old and new constant interpreter variants, `-pedantic`, both C++98 and C++11.
- Important symbols: global `E`, `Foo`, `e1/e2`, namespaces `test1`, `Conditional`, `PR7051`, `PR28903`, `GH112208`.
- Dependencies/integration: tests parser acceptance/recovery, GNU-extension diagnostics, integral constant evaluation, enumerator underlying-type inference, forward enum rules, and malformed nested enum definitions.
- Risks: mixes standard-version-dependent behavior with extension warnings; parser diagnostic wording for malformed enum constructs is fragile.
- Study notes: `test1` is the concise reference for how Clang chooses the promoted type of enumerators based on value range.

## `sources/llvm-project/clang/test/SemaCXX/err-missing-noreturn-1.cpp`
- Purpose: confirms Clang emits the normal missing-return error even when `-Wmissing-noreturn` is enabled.
- Important configuration: `-Wmissing-noreturn -Wreturn-type -Werror=return-type`.
- Important symbols: destructor-bearing `rdar8875247`, function `rdar8875247_test()`.
- Dependencies/integration: checks diagnostic prioritization/interplay between noreturn analysis and guaranteed missing return in a non-void function.
- Risks/study notes: tiny regression guard; destructor presence can affect CFG-based return-path analysis.

## `sources/llvm-project/clang/test/SemaCXX/err-missing-noreturn-2.cpp`
- Purpose: verifies no false positive for missing return when constructing a `[[noreturn]]` object before a trailing statement.
- Important configuration: `-Wmissing-noreturn -Wreturn-type`, `expected-no-diagnostics`.
- Important symbols: `GH63009::S1` with `[[noreturn]]` constructor, `foo()`, `test_1()`.
- Dependencies/integration: depends on flow analysis understanding that construction of `S1` never returns, so subsequent missing-return analysis is irrelevant.
- Risks/study notes: protects against CFG/attribute analysis regressions around `[[noreturn]]` constructors.

## `sources/llvm-project/clang/test/SemaCXX/err_init_conversion_failed.cpp`
- Purpose: checks tailored diagnostics for failed initialization conversions across many contexts.
- Important configuration: `-verify`.
- Important symbols: local cases `test0`..`test14`, struct `S4`, vector typedefs, template namespace `template_test`.
- Dependencies/integration: covers initialization semantic paths for variables, parameters, returns, member initializers, array elements, `new`, vector elements, compound literals, and pointer-to-member type mismatches.
- Risks: value is in the granularity of the diagnostic subject (“variable”, “parameter”, “member subobject”, “vector element”, etc.); refactors that collapse diagnostics would regress UX.
- Study notes: this file is a catalog of initialization sites and their expected user-facing error wording.

## `sources/llvm-project/clang/test/SemaCXX/err_reference_bind_drops_quals.cpp`
- Purpose: ensures reference binding diagnostics accurately report dropped qualifiers on pointer typedefs, including `const`, `volatile`, and `__restrict__`.
- Important configuration: plain `-verify`; `restrict` macro aliases `__restrict__`.
- Important symbols: `ptr` typedef and `test1(...)` with many reference bindings.
- Dependencies/integration: exercises reference initialization plus qualifier decomposition on typedef-expanded pointer types, which is easy to get wrong in diagnostics.
- Risks: relies on exact qualifier-set wording (`const volatile __restrict__` etc.); any normalization/order change affects expectations.
- Study notes: good reference for how Clang models qualifiers on the pointer itself versus the pointee when typedefs hide the spelling.

## `sources/llvm-project/clang/test/SemaCXX/err_typecheck_assign_const.cpp`
- Purpose: broad diagnostics suite for rejecting assignment through const-qualified variables, members, references, return values, nested aggregates, and const member functions.
- Important configuration: `-std=c++11 -verify`.
- Important symbols: `global`, `test3`, `S5`, nested `U1`..`U4`, `C/getc`, `D/E`, `F/G`, `H`, vector cases `OhNo*`.
- Dependencies/integration: hits assignment type checking, const-propagation through member access chains, const-qualified `this`, const return-value diagnostics, and vector/array element mutation in const contexts.
- Risks: many paths intentionally choose the “best” const source to cite in the error/note pair; changes in note-selection heuristics can break this.
- Study notes: compare direct-const object errors versus “within const member function” errors; Clang distinguishes them carefully.

## `sources/llvm-project/clang/test/SemaCXX/err_typecheck_assign_const_filecheck.cpp`
- Purpose: checks not just that const-assignment diagnostics happen, but that Clang reports the most relevant const source(s) and avoids extra notes.
- Important configuration: pipes stderr into `FileCheck` rather than `-verify`.
- Important symbols: nested aggregate graph `A -> B -> C -> D -> E` with const, mutable, static, and accessor variations; tests `test1`..`test5`.
- Dependencies/integration: targets diagnostic note selection and suppression logic for deep member-access assignment failures.
- Risks: brittle by design against wording/ordering changes; however, it protects high-value UX behavior in complex chained expressions.
- Study notes: `test2`/`test3` are especially useful for understanding Clang’s “one note vs two notes” policy.

## `sources/llvm-project/clang/test/SemaCXX/eval-crashes.cpp`
- Purpose: crash-regression collection for constant evaluation / initialization edge cases in C++17-era semantics.
- Important configuration: `-std=c++1z -verify`.
- Important symbols: namespaces `pr32864_0`, `pr33140_*`, `GH67317`, `GH96670`; cases include defaulted refs, designated initializers, reference members, default args, and NTTP references.
- Dependencies/integration: exercises evaluator robustness more than specific diagnostics, across initialization, array/list formation, constexpr defaults, and template argument binding.
- Risks: many tests exist only because they once crashed; semantically small edits can accidentally stop exercising the bug path.
- Study notes: comments flag one still-disabled crash scenario in `pr33140_6`, which is useful context for outstanding evaluator limitations.

## `sources/llvm-project/clang/test/SemaCXX/eval-sizeof-dependent-type.cpp`
- Purpose: ensures `sizeof(T)` inside dependent contexts works in constant-evaluated aggregate initialization without errors.
- Important configuration: `x86_64-unknown-linux-gnu`, `-std=c++11`.
- Important symbols: simple `array` template and `s<T>` with `array<int,1> v{static_cast<int>(sizeof(T) / sizeof(T))};`.
- Dependencies/integration: covers dependent `sizeof`, brace initialization of aggregates, and value-dependent constant folding.
- Risks/study notes: very small regression guard; useful because dependent `sizeof` frequently interacts with constant-expression machinery and template instantiation timing.

## `sources/llvm-project/clang/test/SemaCXX/exception-spec-no-exceptions.cpp`
- Purpose: confirms exception-spec checking is suppressed when C++ exceptions are not enabled, even if `-fexceptions` / ObjC exceptions are on.
- Important configuration: explicitly excludes `-fcxx-exceptions`; uses `%std_cxx98-14`, `-fexceptions`, `-fobjc-exceptions`, `expected-no-diagnostics`.
- Important symbols: redeclaration case `test0::foo`, override case `test1::{A,B}`, call-site permissiveness case `test2`.
- Dependencies/integration: tests semantic gating: exception specifications should not be meaningfully enforced as C++ exception rules without `-fcxx-exceptions`.
- Risks/study notes: important mode-combination test; easy to regress when shared exception-spec code forgets to consult language options.

## `sources/llvm-project/clang/test/SemaCXX/exception-spec.cpp`
- Purpose: targeted C++11 exception-specification tests, especially `noexcept` matching on redeclarations, friends, special members, overrides, and dependent `noexcept(noexcept(...))`.
- Important configuration: `-fcxx-exceptions -std=c++11 -verify`.
- Important symbols: `MissingOnTemplate::foo`, `UseBeforeComplete1`..`4`, `ThrowingDtor`, `AssignmentOp::{B,D1,D2}`, `OverloadedFunctions::f`.
- Dependencies/integration: covers redeclaration merging, implicit destructor exception specs before class completion, override covariance plus exception strictness, and dependent `noexcept` computation in templates.
- Risks: matching implicit vs explicit exception specs is subtle and completion-order dependent; these are easy semantic regressions when special-member logic changes.
- Study notes: `UseBeforeComplete*` is the most instructive cluster for understanding how Clang handles friend declarations of special members before the enclosing type is complete.

## `sources/llvm-project/clang/test/SemaCXX/exceptions-seh.cpp`
- Purpose: validates interaction between C++ semantics and Windows SEH constructs (`__try`, `__except`, `_exception_code`, `_exception_info`).
- Important configuration: Windows MSVC triple, `-fblocks`, `-fms-extensions`, both C++03 and C++11, `-fexceptions -fcxx-exceptions`.
- Important symbols: `safe_div`, `bad_builtin_scope`, `bad_builtin_scope_template`, `use_seh_after_cxx`, `use_cxx_after_seh`, lambda/block/global-block cases, `dependent_filter`.
- Dependencies/integration: spans parser support for SEH, builtin scoping restrictions, template instantiation of builtin references, mutual exclusion of SEH and C++ `try` in one function, and ban on SEH in blocks/captured regions.
- Risks: platform-specific and extension-specific; diagnostics must remain precise because misuse is otherwise hard to debug.
- Study notes: the file clearly separates valid SEH usage, builtin scoping, C++/SEH mixing rules, and dependent filter-type checking.

## `sources/llvm-project/clang/test/SemaCXX/exceptions.cpp`
- Purpose: comprehensive C++ exception semantic tests for `try`/`catch`, `throw`, jump restrictions, constructor function-try-blocks, exception specifications, handler ordering, abstract/incomplete types, and VLA catches.
- Important configuration: split runs for pre-C++17 and C++17+, with `-fcxx-exceptions -fexceptions`.
- Important symbols: incomplete `A`, `Abstract`, `BadReturn`, namespaces `Decay`, `HandlerInversion`, `ConstVolatileThrow`, `ConstVolatileCatch`, `PR28047`.
- Dependencies/integration: touches exception object type formation, catch parameter legality, control-flow analysis across try/catch scopes, function-try-block rules, old dynamic exception specifications, and handler reachability.
- Risks: wide surface area and version sensitivity; note-heavy control-flow diagnostics are especially brittle.
- Study notes: `jumps()` is the key CFG/control-flow regression section, while `HandlerInversion` documents Clang’s reachability warning policy for catch clauses.

## `sources/llvm-project/clang/test/SemaCXX/explicit.cpp`
- Purpose: tests `explicit` constructors and conversion operators across copy/direct/list initialization, contextual conversions to `bool`, `new`, `delete`, callable objects, and duplicate `explicit`.
- Important configuration: C++11 and C++20 runs.
- Important symbols: namespaces `Constructor`, `Conversion`, `pr8264`, `PR18777`, `DoubleDiags`; types `A/B/C`, `Z`, `Bool/NotBool`, `Ptr/NotPtr`, `FP/NotFP`.
- Dependencies/integration: exercises overload resolution candidate filtering, contextual conversion rules, explicit conversion operator usability in various grammar contexts, and user-facing notes.
- Risks: explicit-conversion rules differ by context in non-obvious ways; this file protects those distinctions. Some tests also target duplicate diagnostics and note placement.
- Study notes: `testBool()` is the best compact guide to where explicit `operator bool` is and is not considered.

## `sources/llvm-project/clang/test/SemaCXX/explicitly-defaulted.cpp`
- Purpose: checks that explicitly defaulted special members become implicitly deleted when bases or members have deleted corresponding operations, and that diagnostics suggest `delete`.
- Important configuration: `-std=c++11 -verify`.
- Important symbols: `Deleted`, `Derive`, `Member`, template `TDerive<T>`, alias `ShouldDelete`.
- Dependencies/integration: depends on special-member generation, deleted-function propagation from bases/members, warning emission for explicitly-defaulted-but-deleted functions, and template instantiation notes.
- Risks: fix-it/note behavior is part of the contract here; changes in special-member reasoning or note wording can break expectations.
- Study notes: `Derive` and `Member` mirror each other for base-driven vs field-driven deletion.

## `sources/llvm-project/clang/test/SemaCXX/expression-traits.cpp`
- Purpose: extensive test suite for Clang intrinsics `__is_lvalue_expr` and `__is_rvalue_expr`, mapped to C++03 expression-category rules.
- Important configuration: C++98, with and without the experimental constant interpreter; contains a local `static_assert` emulation.
- Important symbols: macros `ASSERT_LVALUE` / `ASSERT_RVALUE`; many functions grouped by standard section (`basic_lval_*`, `expr_prim_*`, `expr_dynamic_cast_*`, etc.); helper types `Class`, `BaseClass`.
- Dependencies/integration: tests semantic classification of expressions across literals, function calls, casts, member access, conditionals, assignments, comma expressions, pointer-to-member ops, and template non-type parameters.
- Risks: because this targets Clang-only intrinsics, it is effectively executable documentation of their intended semantics. Some overloaded/member-template references intentionally expect frontend extension errors.
- Study notes: the comments are the real guide; each block ties directly to a standard paragraph, making this a semantic reference file rather than just a regression suite.

## `sources/llvm-project/clang/test/SemaCXX/expressions.cpp`
- Purpose: mixed regression tests for ordinary expression semantics and warnings, mainly logical-operator-with-constant diagnostics plus a few language corner cases.
- Important configuration: same file run in default, C++98, and C++11 modes with `-Wno-constant-conversion`.
- Important symbols: overload set `choice`, `test1::bar`, template `S<A,B>`, `pr16992::getsz`, macro-driven `test4`.
- Dependencies/integration: covers result type of `!`, addressability of `register` variables, volatile assignment result typing, enum compound assignment rejection, and warning heuristics for suspicious `&&`/`||` with constants.
- Risks: warning heuristics are user-visible and easy to perturb; macro-expanded constants in `test4` ensure diagnostics survive preprocessing patterns.
- Study notes: `test2` and template `S` are the main warning-coverage sections; the rest are small semantic regressions.

## `sources/llvm-project/clang/test/SemaCXX/ext-int-asm.cpp`
- Purpose: verifies `_BitInt` values are rejected as inline-assembly inputs/outputs in both MS-style and GNU-style asm.
- Important configuration: requires x86 target, uses `-fasm-blocks`, `-Wimplicit-int-conversion`, `x86_64-gnu-linux`.
- Important symbols: `NotAllowedInInlineAsm(_BitInt(9) in, _BitInt(9) out)`.
- Dependencies/integration: ties new integer type support into inline-asm operand constraint/type validation.
- Risks/study notes: narrow ABI/tooling relevance; important because accepting unsupported asm operand types would surface later as backend or codegen failures instead of frontend diagnostics.

## `sources/llvm-project/clang/test/SemaCXX/ext-int.cpp`
- Purpose: broad semantic coverage for C23/C++ `_BitInt` support in C++ mode: declarations, templates, overloads, promotions, constexpr bounds, vectors, atomics, enums, bit-fields, casts, and type traits.
- Important configuration: `aarch64-unknown-unknown`, `-Wimplicit-int-conversion -Wno-unused -Wunevaluated-expression`.
- Important symbols: `HasExtInt`, `ExtIntTemplParam`, deduction helpers, `Ops`, `ConstexprBitsize`, overload sets `overloaded`/`overloaded2`, bit-field structs, `ImplicitCasts`, `Ternary`.
- Dependencies/integration: spans parser/type system support for `_BitInt`, constant-expression evaluation of widths, template argument deduction, usual arithmetic conversions, vector legality, `_Atomic` restrictions, bit-field layout, overload resolution, and diagnostics for narrowing/truncation.
- Risks: very broad and ABI-relevant; changes in promotion rules, max-width policy, alignment/size, or `_BitInt` canonical typing can break front- and back-end assumptions.
- Study notes: `Ops()` is the semantic core for arithmetic result typing, while earlier declarations validate surface syntax and bounds rules.

## `sources/llvm-project/clang/test/SemaCXX/ext-vector-type-conditional.cpp`
- Purpose: tests GNU/Clang vector conditional operator semantics for extended vector types, including condition convertibility, operand compatibility, result typing, template dependence, and incompatibility with GCC-style `vector_size` vectors.
- Important configuration: `x86_64-linux-pc`, `-std=c++17`, exceptions enabled; intentionally depends on `long long` differing from `int`.
- Important symbols: many vector aliases (`FourShorts`, `TwoInts`, `FourFloats`, etc.), `Condition()`, `Operands()`, `ResultTypes()`, dependent-template helpers, `FourShortsVS`.
- Dependencies/integration: targets type checking of vector conditionals, scalar-to-vector promotion rules, enum rejection, result-type computation, template instantiation diagnostics, and the distinction between extended vectors and GCC vector types.
- Risks: diagnostics are very type-spelling-specific and depend on element count/size reasoning. This is tooling- and ABI-adjacent because vector type compatibility affects codegen paths.
- Study notes: `ResultTypes()` provides the clearest summary of Clang’s chosen typing rules; `mix_vector_types()` documents the non-interoperability boundary between `ext_vector_type` and `vector_size`.
