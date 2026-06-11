## `sources/llvm-project/clang/test/Preprocessor/x86_target_features.c`
Purpose: exhaustive preprocessor regression test for x86 feature macros under many `-m*`, `-mno-*`, `-march=*`, target, and APX/AVX10 combinations. Important symbols/configuration are the `RUN:` lines and `FileCheck` prefixes asserting macro implication and dependency rules such as AVX enabling SSE tiers, feature negation clearing dependent macros, target-width-sensitive `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_16`, and newer feature families like AMX, AVX512, AVX10, Key Locker, APX. Dependencies/integration: Clang driver/cc1 macro emission plus `FileCheck`; this is effectively a specification for target feature gating. Risk/study note: coverage is broad but brittle to feature-renaming or dependency-graph changes, so this file is a good map of Clang’s intended x86 macro contract.

## `sources/llvm-project/clang/test/Preprocessor/zos-target.c`
Purpose: validates z/OS target-level parsing for `-mzos-target=*` and whether `__TARGET_LIB__` is defined. Important cases cover `current`, named levels like `zosv2r5`, raw hex forms, discontinued-level diagnostics, and invalid-argument diagnostics. Dependencies/integration: gated by `REQUIRES: target={{s390x-ibm-zos}}`; exercises driver/frontend option parsing rather than C semantics. Risk/study note: the exact diagnostic text is part of the test surface, so wording changes will break it.

## `sources/llvm-project/clang/test/Profile/Inputs/profiled_header.h`
Purpose: tiny profiled header payload used by other profile tests to distinguish header-defined functions from main-file functions. Important symbol is `function_in_header(int)` with a single conditional. Integration role: included by `c-unprofiled.c` to prove profile data can exist only for header code. Risk/study note: intentionally minimal; any extra control flow would perturb counter layouts in dependent tests.

## `sources/llvm-project/clang/test/Profile/branch-logical-mixed.cpp`
Purpose: checks branch-coverage instrumentation placement for mixed logical `&&`/`||` expressions, especially RHS true/false counters. Important symbol is `func()`; the `CHECK` indices against `@__profc__Z4funcv` verify exact counter-slot allocation for chained logicals and mixed nesting. Dependencies/integration: runs `clang_cc1` with `-fprofile-instrument=clang` and inspects emitted LLVM IR. Risk/study note: counter numbering is highly structural, so this is a sensitive regression detector for CFG lowering changes.

## `sources/llvm-project/clang/test/Profile/branch-profdup.cpp`
Purpose: ensures logical-operator RHS profiling does not duplicate side-effectful RHS evaluation. Important symbols are `test1`..`test8` plus external callees `fvalN`; each uses `CHECK-COUNT-1`/`CHECK-NOT` to assert only one call appears in IR. Integration role: guards correctness of profile instrumentation around short-circuit codegen. Risk/study note: this is about semantic preservation, not only counter placement.

## `sources/llvm-project/clang/test/Profile/c-avoid-direct-call.c`
Purpose: verifies value profiling does not instrument a plain direct call target. Important symbol is `main`; `CHECK-NOT` asserts no `__llvm_profile_instrument_target` around `foo(21)`. Dependencies/integration: uses `-enable-value-profiling` and LLVM IR inspection. Study note: complements indirect-call tests by defining the non-instrumented baseline.

## `sources/llvm-project/clang/test/Profile/c-captured.c`
Purpose: tests profile generation and profile use for `#pragma clang __debug captured` regions lowered into internal `__captured_stmt*` functions. Important symbols are `debug_captured`, generated counters `__profc_*`, and branch-weight metadata `!prof` recovered from merged profile data. Integration role: proves captured-statement outlining participates in both instrumentation and PGO use. Risk/study note: this file is a useful example of how outlined helper bodies get independent profile identities.

## `sources/llvm-project/clang/test/Profile/c-collision.c`
Purpose: verifies that a small CFG/source change alters the function hash used for profile matching. Important symbol is `foo`; the `EXTRA` macro inserts one nested `if`, and the test checks the second hash field in `@__profd_foo` changes while the name hash remains stable. Integration role: guards stale-profile detection accuracy. Study note: the test documents hash sensitivity to structural differences, not whitespace/source-order trivia.

## `sources/llvm-project/clang/test/Profile/c-counter-overflows.c`
Purpose: validates branch weights derived from huge counts are scaled into signed 32-bit metadata rather than truncated. Important structure is the loop/if/switch with comments spelling out scaling math and expected `!prof` values. Dependencies/integration: consumes merged frontend profile text and inspects emitted branch metadata. Risk/study note: negative `i32` literals are intentional two’s-complement encodings of large unsigned weights.

## `sources/llvm-project/clang/test/Profile/c-general.c`
Purpose: large coverage test for frontend PGO over general C constructs: loops, conditionals, early exits, gotos, switches, boolean operators, ternaries, do-loop fallthrough, macros, and compatibility with older `.profdata` versions. Important symbols are `simple_loops`, `conditionals`, `early_exits`, `jumps`, `switches`, `big_switch`, `boolean_operators`, `boolop_loops`, `conditional_operator`, `do_fallthrough`, `static_func`, plus macro checks for `__LLVM_INSTR_PROFILE_GENERATE` and `__LLVM_INSTR_PROFILE_USE`. Integration role: this is a broad contract test for counter allocation in generation mode and branch-weight reconstruction in use mode. Risk/study note: because it checks many exact counter indices and metadata tuples, it is a central regression net for Clang frontend instrumentation.

## `sources/llvm-project/clang/test/Profile/c-generate.c`
Purpose: checks `-fprofile-instrument-path=` handling, `-fprofile-instrument=none`, and invalid enum diagnostics. Important checks verify the embedded filename constant, absence of `__llvm_prf*` symbols when disabled, and the precise error for garbage mode. Integration role: covers driver/frontend option plumbing rather than CFG behavior. Study note: very small but important for CLI compatibility.

## `sources/llvm-project/clang/test/Profile/c-indirect-call.c`
Purpose: verifies value profiling instrumentation for indirect calls in C, including ABI-sensitive parameter extension on `s390x`. Important symbols are global function pointer `foo`, `main`, and declaration shape of `__llvm_profile_instrument_target(i64, ptr, i32[ zeroext])`. Integration role: checks target ABI affects runtime hook signature while preserving instrumentation ordering. Risk/study note: useful for spotting calling-convention mismatches in profiling runtime interfaces.

## `sources/llvm-project/clang/test/Profile/c-linkage-available_externally.c`
Purpose: ensures profile counters/data for `available_externally`/inline functions survive and use expected linkonce ODR linkage. Important symbols are `foo`, `@__profc_foo`, `@__profd_foo`, and optionally `@__profbm_foo` under `-fcoverage-mcdc`. Integration role: guards optimization/linkage interactions that could drop profiling data too early. Study note: this is specifically about symbol linkage and section placement, not runtime counts.

## `sources/llvm-project/clang/test/Profile/c-linkage.c`
Purpose: checks profiling counter/data linkage for ordinary, weak, `main`, and internal static C functions. Important symbols are `foo`, `foo_weak`, `foo_internal`, and their expected `__profc_*`/`__profd_*` linkage classes (`private` vs `weak hidden`). Integration role: validates name mangling and visibility rules in frontend profiling emission. Risk/study note: any linkage refactor in IRGen can break this file without changing semantics.

## `sources/llvm-project/clang/test/Profile/c-mcdc-class.cpp`
Purpose: tests MC/DC bitmap instrumentation inside C++ constructor and destructor bodies. Important symbols are `Value::Value`, `Value::~Value`, `@__profbm_*`, `@__profc_*`, and the temporary `%mcdc.addr` used to build bit indices before updating the bitmap. Integration role: proves MC/DC logic works for special member functions, not only normal functions. Study note: comments document the exact per-condition shift scheme and bitmap update sequence.

## `sources/llvm-project/clang/test/Profile/c-mcdc-logicalop-ternary.c`
Purpose: validates MC/DC instrumentation for a ternary whose true arm contains `&&` and false arm contains `||`. Important symbols are `test`, `@__profbm_test`, and three separate MCDC temporaries/paths (`cond.true`, `land.end`, `cond.false`, `lor.end`). Integration role: exercises path-sensitive bitmap updates across nested expression forms. Risk/study note: the `NOMCDC` checks establish that plain coverage mapping must not emit MC/DC state.

## `sources/llvm-project/clang/test/Profile/c-mcdc-nested-ternary.c`
Purpose: checks MC/DC lowering for a ternary embedded inside a larger logical-AND chain. Important details are the single-byte `@__profbm_test`, one `%mcdc.addr`, and condition ID ordering for `c/d`, then `e`, then `f`. Integration role: confirms nested conditional expressions contribute correctly to a shared decision bitmap. Study note: the comments expose Clang’s internal condition numbering rather than source order alone.

## `sources/llvm-project/clang/test/Profile/c-mcdc-not.c`
Purpose: tests MC/DC with logical negation, nested disjunction/conjunction, and a second function `internot` stressing branch-index encoding through many `!` operators. Important symbols are `@__profbm_test`, `@__profc_test`, `@__profbm_internot`, and repeated `xor i1` checks for `!` lowering. Integration role: guards correctness of MC/DC on normalized boolean trees, including inversion. Risk/study note: `internot` is effectively a white-box spec for the encoded transition table.

## `sources/llvm-project/clang/test/Profile/c-mcdc.c`
Purpose: base MC/DC test for `((a && b) || ((c && d) || (e && f)))`, including both optimized emission and `-disable-llvm-passes` intrinsic form. Important symbols are `@__profbm_test`, `@__profc_test`, `%mcdc.addr`, `llvm.instrprof.mcdc.parameters`, and `llvm.instrprof.mcdc.tvbitmap.update`. Integration role: documents the handoff between frontend emission and later profiling passes. Study note: `NOPROFPASS` shows the pre-lowered abstraction; `MCDC` shows the expanded IR contract.

## `sources/llvm-project/clang/test/Profile/c-outdated-data.c`
Purpose: verifies diagnostics when profile data is partially mismatched or missing. Important symbols are `no_usable_data`, `no_data`, and `main`; the real payload is the two warning forms, with and without `-Wprofile-instr-missing`. Integration role: tests profile-reader reporting rather than codegen. Study note: it distinguishes “mismatched data ignored” from “no data”.

## `sources/llvm-project/clang/test/Profile/c-ternary.c`
Purpose: regression test for ternary expressions lowered to `select`, ensuring only the true condition evaluation increments the counter. Important symbol is `f1`; `CHECK` matches `zext` of the condition into a counter increment and then a `select`. Integration role: protects a subtle optimization/codegen path from overcounting. Risk/study note: tied to PR32019.

## `sources/llvm-project/clang/test/Profile/c-unprofiled-blocks.c`
Purpose: ensures blocks with zero/no profile execution do not receive misleading branch-weight metadata. Important symbols are `never_called`, `dead_code`, and `main`; top-level profiled branches can get `!prof`, but unreachable inner branches must remain plain `br`/`switch`. Integration role: protects PGO consumers from false hot/cold hints on dead code. Study note: loop metadata may still exist; the key is absence of branch weights.

## `sources/llvm-project/clang/test/Profile/c-unprofiled.c`
Purpose: verifies whole-file “unprofiled” diagnostics when only included header code has matching profile data. Important pieces are inclusion of `profiled_header.h`, alternate `GENERATE_OUTDATED_DATA` branch, and warning `no profile data available for file "c-unprofiled.c"`. Integration role: file-level profile attribution test. Study note: the header helper is intentionally the only profiled function.

## `sources/llvm-project/clang/test/Profile/c-unreachable-after-switch.c`
Purpose: regression test that profiling does not emit a counter for code made unreachable after a `switch` with immediate `return`. Important symbol is `foo`; `CHECK-NOT` guards against an extra store into `@__profc_foo`. Integration role: prevents crashes in later passes like `GlobalDCE`. Study note: small but specifically about unreachable counter suppression.

## `sources/llvm-project/clang/test/Profile/coverage-prefix-map.c`
Purpose: validates path rewriting in coverage mapping records for absolute paths, relative paths, `-fcoverage-prefix-map`, `-fcoverage-compilation-dir`, and option ordering. Important configuration is the test harness that creates a clean directory and the checks against `@__llvm_coverage_mapping` string payloads. Integration role: driver/frontend path canonicalization contract for coverage artifacts. Risk/study note: ordering semantics matter; later prefix-map flags override earlier ones.

## `sources/llvm-project/clang/test/Profile/cxx-abc-deleting-dtor.cpp`
Purpose: ensures deleting destructor variants are not separately instrumented in either MSVC or Itanium C++ ABI. Important symbols are ABI-mangled destructor variants (`D0/D1/D2`, `??_G`, `??1`) and absence of `__profn_`/counter emission on deleting forms while base destructors still increment profiles. Integration role: protects special-member ABI lowering from double-counting and spurious profile symbols. Study note: the pure-virtual base deleting dtors intentionally trap without instrumentation.

## `sources/llvm-project/clang/test/Profile/cxx-class.cpp`
Purpose: tests instrumentation and profile-use metadata for C++ methods, constructors, destructors, virtual-base constructor/destructor cases, and a wrapper function. Important symbols are `Simple::{C2,D2,method}`, `Derived::{C1,D2}`, `simple_wrapper`, and their `__profc_*` counters plus recovered branch weights. Integration role: maps how frontend profiling treats ordinary and special member functions under Itanium ABI. Study note: this file is a compact reference for profiled C++ member manglings.

## `sources/llvm-project/clang/test/Profile/cxx-hash-v2.cpp`
Purpose: ensures function hashes in legacy/new profile data remain unique across many CFG shapes, preventing interchangeable/stale matches. Important content is a catalog of functions differing by small control-flow variations: loop placement, gotos, range-for, try/catch, throw, and logical negation. Integration role: regression suite for the function hashing algorithm used by profile matching. Study note: no direct `FileCheck` on IR; absence of stale-profile warnings is the success criterion.

## `sources/llvm-project/clang/test/Profile/cxx-implicit.cpp`
Purpose: ensures implicit special members generated for base classes are not instrumented, while explicit/defaulted members on `Derived` are. Important symbols are implicit `Base` constructors/assignments versus visible `Derived` ctors and assignment operators. Integration role: keeps profiling limited to user-authored or explicitly defaulted code where intended. Risk/study note: the test is sensitive to when Clang considers a function “implicit” versus “defaulted but emitted”.

## `sources/llvm-project/clang/test/Profile/cxx-indirect-call.cpp`
Purpose: C++ analogue of indirect-call value profiling, but through an `invoke` inside `try`/`catch`. Important symbols are global `foo`, `main`, and `__llvm_profile_instrument_target` inserted before `invoke void [[REG1]]()`. Integration role: confirms EH paths do not suppress indirect-call value profiling. Study note: this covers `invoke` rather than plain `call`.

## `sources/llvm-project/clang/test/Profile/cxx-lambda.cpp`
Purpose: tests separate instrumentation of a function and its internal lambda closure call operator, across generate and use modes. Important symbols are `lambdas`, lambda `operator()`, their `__profc_*` globals, and branch-weight metadata for outer and inner bodies. Integration role: proves outlined closure methods get independent profile identities and weights. Study note: the lambda counter name uses the synthetic file+closure mangling.

## `sources/llvm-project/clang/test/Profile/cxx-linkage.cpp`
Purpose: checks expected linkage of profiling symbols for ordinary, weak, `main`, and inline C++ functions. Important symbols are `foo`, `foo_weak`, `foo_inline`, and corresponding `__profc__*`/`__profd__*` with `private`, `weak hidden`, and `linkonce_odr hidden` linkage. Integration role: C++ counterpart to the C linkage test, with mangled names and ODR inline behavior. Study note: target-dependent linkage details are normalized here for Darwin.

## `sources/llvm-project/clang/test/Profile/cxx-missing-bodies.cpp`
Purpose: regression test that PGO use does not crash when profile data names functions whose bodies are absent in the current TU, especially destructor variants on Windows. Important checks are `GEN-NOT` against deleting/complete destructor profile names and a successful `-fprofile-instrument-use` compile. Integration role: robustness test for profile lookup against partial class definitions. Study note: no IR content is asserted during use; “does not crash” is the main contract.

## `sources/llvm-project/clang/test/Profile/cxx-never-executed-branch.cpp`
Purpose: ensures Clang does not emit `llvm.expect` when a profiled branch was never executed, but still may emit it for profiled code that exists. Important symbols are `is_in_profile` and `is_not_in_profile`, both using `[[likely]]`; only the second should get `llvm.expect`. Integration role: combines source likelihood hints with PGO data quality. Study note: this distinguishes “branch had zero count in profile” from “function absent from profile”.

## `sources/llvm-project/clang/test/Profile/cxx-rangefor.cpp`
Purpose: validates frontend profiling for C++11 range-for loops with `continue`, `break`, and post-loop conditionals. Important symbol is `range_for`; `__profc__Z9range_forv` has five counters, and `PGOUSE` checks loop/branch weights. Integration role: covers desugared range-for control flow under PGO. Study note: useful for understanding how range-for becomes ordinary branches in IR.

## `sources/llvm-project/clang/test/Profile/cxx-stmt-initializers.cpp`
Purpose: tests instrumentation around C++17 statement initializers in `switch` and `if`. Important symbols are `switch_init` and `if_init`; each expects three counters: entry, initializer condition, and successor block. Integration role: guards newer syntax desugarings in profiling. Study note: the test is about counter placement, not branch weights from profile use.

## `sources/llvm-project/clang/test/Profile/cxx-structors.cpp`
Purpose: checks which constructor/destructor variants get profile data in C++ object initialization at global scope and in `main`. Important symbols are `Foo`, `Bar`, `Baz`, `Quux`; base variants (`C2/D2`) should be instrumented, while complete variants (`C1/D1`) should not. Integration role: ABI-aware special-member profiling regression test. Study note: global object definitions force constructor emission without needing explicit calls.

## `sources/llvm-project/clang/test/Profile/cxx-templates.cpp`
Purpose: ensures each template instantiation gets its own profile counters and profile-use weights. Important symbols are `loop<0>` and `loop<100>` with separate `__profc__Z4loopILj0EEvv` and `__profc__Z4loopILj100EEvv`. Integration role: proves profiling keys off instantiated mangled names, not template source alone. Study note: the differing branch weights are a clean demonstration of per-instantiation profile identity.

## `sources/llvm-project/clang/test/Profile/cxx-throws.cpp`
Purpose: tests profiling across C++ exceptions, including throws inside loops, catches, and unreachable code after a throw. Important symbols are `throws`, `unreachable`, `@__profc_*`, and branch-weight metadata recovered for both normal and catch paths. Integration role: ensures EH CFG edges and never-reached blocks interact correctly with PGO. Study note: `PGOGEN-EXC`/`PGOUSE-EXC` isolate catch-block checks because catch code motion can reorder blocks.

## `sources/llvm-project/clang/test/Profile/cxx-virtual-destructor-calls.cpp`
Purpose: verifies only base destructor bodies, not complete or deleting destructor variants, get profile counters for a class with virtual destruction and member teardown. Important symbol is `B::~B`; `D2` has counters/data, `D1` and `D0` must not. Integration role: narrow ABI regression focused on virtual destructor call graph lowering. Study note: complements the broader deleting-dtor ABI test.

## `sources/llvm-project/clang/test/Profile/debug-info-instr_profile_switch.cpp`
Purpose: checks that injected profile counter increments inside `switch` cases get line-0/block-scope debug locations instead of misleading user source locations. Important symbols are `main`, `@__profc_main`, and metadata nodes `![[CTR_LOC]]`, `![[BLOCK_SCOPE]]`. Integration role: debug-info quality test for profiling instrumentation. Study note: this is about debugger/source attribution correctness, not profiling semantics.

## `sources/llvm-project/clang/test/Profile/def-assignop.cpp`
Purpose: ensures defaulted copy/move assignment operators are instrumented and included in coverage mapping. Important symbols are `A::operator=(const A&)` and `A::operator=(A&&)` plus coverage section record count checks. Integration role: validates emitted defaulted special members behave like explicit bodies for profiling/coverage. Study note: `B` exists to force non-trivial member semantics.

## `sources/llvm-project/clang/test/Profile/def-ctors.cpp`
Purpose: tests instrumentation and coverage mapping for defaulted and copy constructors in a derived class. Important symbols are `Derived::Derived()` and `Derived::Derived(const Derived&)`, with counter increments and five coverage function records total. Integration role: special-member coverage/profiling regression. Study note: global `Derived dd;` forces some constructor emission independent of `main`.

## `sources/llvm-project/clang/test/Profile/def-dtors.cpp`
Purpose: verifies a defaulted derived destructor is instrumented and represented in coverage mapping. Important symbol is `Derived::~Derived()` (`D2` body) and the expected five coverage-function records. Integration role: destructor counterpart to defaulted ctor/assignop tests. Study note: this test also proves destruction of a stack object in `main` is enough to require emitted body/counters.

## `sources/llvm-project/clang/test/Profile/func-entry.c`
Purpose: checks `function_entry_count` metadata attachment from profile use. Important symbols are `foo`, `main`, and metadata nodes `[[FOO]]`/`[[MAIN]]` containing counts `1000` and `1`. Integration role: distinct from branch weights; this validates function-level entry summary propagation. Study note: uses `-disable-llvm-passes` to inspect raw frontend annotations.

## `sources/llvm-project/clang/test/Profile/gcc-flag-compatibility-aix.c`
Purpose: tests GCC-compatible `-fprofile-generate[=<dir>]` and `-fprofile-use[=<dir>|<file>]` semantics on AIX, including historical `-flto` usage. Important checks cover emitted profiling globals, derived default filenames, and both Clang FE and LLVM IR profile formats. Integration role: driver compatibility and profile-path resolution on an AIX target. Study note: path handling rather than CFG behavior is the core concern.

## `sources/llvm-project/clang/test/Profile/gcc-flag-compatibility.c`
Purpose: non-AIX version of GCC flag compatibility tests for profile generate/use path semantics. Important checks mirror the AIX file: profiling globals emitted, `/default.profraw` and `/default.profdata` resolution, and use of both FE and IR profiles. Integration role: cross-driver compatibility test for mainstream targets. Study note: the AIX file exists because that platform historically needed a distinct driver path.

## `sources/llvm-project/clang/test/Profile/misexpect-branch-cold.c`
Purpose: confirms `-Wmisexpect` stays quiet when an `unlikely` branch annotation matches profile data. Important symbols are macros `likely/unlikely` and function `bar`. Integration role: negative test for the misexpect diagnostic. Study note: depends on external proftext rather than IR shape.

## `sources/llvm-project/clang/test/Profile/misexpect-branch-nonconst-expected-val.c`
Purpose: ensures misexpect does not warn when the expected value passed to `__builtin_expect` is non-constant. Important symbol is `bar` using `buzz()` as the second operand to `__builtin_expect`. Integration role: diagnostic gating test. Study note: “no diagnostics” here is about analyzability, not runtime likelihood.

## `sources/llvm-project/clang/test/Profile/misexpect-branch-unpredictable.c`
Purpose: verifies no misexpect warning for `__builtin_unpredictable` when profile data agrees. Important symbol is macro `unpredictable` wrapping a boolean condition in `bar`. Integration role: negative test for another prediction primitive. Study note: this distinguishes `__builtin_unpredictable` handling from `__builtin_expect`.

## `sources/llvm-project/clang/test/Profile/misexpect-branch.c`
Purpose: positive misexpect diagnostic test for incorrectly annotated `likely` and `unlikely` branches, plus CLI validation that tolerance requires PGO data. Important symbols are `bar`, `fizz`, `likely`, `unlikely`, and the `NO_PGO` error check for `-fdiagnostics-misexpect-tolerance=` without profile info. Integration role: core frontend diagnostic coverage for branch prediction annotations. Study note: it tests both exact-location warnings and broader function-level warnings.

## `sources/llvm-project/clang/test/Profile/misexpect-switch-default.c`
Purpose: tests misexpect warnings on `switch (__builtin_expect(condition, 6))` where the profiled distribution contradicts the expected default-like path. Important structure is the multi-case switch with `default: __builtin_unreachable()`. Integration role: extends misexpect diagnostics from branches to switches, specifically default-case expectations. Study note: warning text is the main contract.

## `sources/llvm-project/clang/test/Profile/misexpect-switch-nonconst.c`
Purpose: verifies no misexpect warning when a switch expectation uses a non-constant expected value (`rand()`). Important symbol is `main` with nested loops and `switch (__builtin_expect(condition, rand()))`. Integration role: diagnostic suppressor test matching the branch non-const case. Study note: source is intentionally heavier only to give realistic profile shape.

## `sources/llvm-project/clang/test/Profile/misexpect-switch-only-default-case.c`
Purpose: ensures no misexpect warning when a switch has only a `default` case, so prediction information is not meaningful. Important symbol is `main` with `switch (__builtin_expect(condition, 0)) { default: ... }`. Integration role: edge-case diagnostic filtering. Study note: this prevents noisy warnings on degenerate switches.

## `sources/llvm-project/clang/test/Profile/misexpect-switch.c`
Purpose: positive diagnostic test for a misannotated switch expected value. Important structure is `switch (__builtin_expect(condition, 0))` where profile data prefers the default path. Integration role: switch analogue of `misexpect-branch.c`. Study note: only one warning site is checked, keeping focus on default switch behavior.

## `sources/llvm-project/clang/test/Profile/profile-does-not-exist-ir.c`
Purpose: regression test for clean error handling when LLVM IR profile input path does not exist. Important content is the IR `define i32 @main()` and error checks ensuring no assertion failure. Integration role: robustness test for `-fprofile-instrument-use=llvm`. Study note: unlike C-source variant, this enters through `-x ir`.

## `sources/llvm-project/clang/test/Profile/profile-does-not-exist.c`
Purpose: source-language version of nonexistent-profile-path handling for Clang FE profiles. Important symbol is `main`; the test checks for a user-facing “error in reading profile” diagnostic and absence of assertion failure. Integration role: robustness of profile file loading on source compilation. Study note: paired with the IR test above.

## `sources/llvm-project/clang/test/Profile/profile-summary.c`
Purpose: ensures profile summary metadata is attached when using profile data. Important symbols are `begin`, `end`, `main`, and metadata nodes carrying `"ProfileSummary"` and `"DetailedSummary"`. Integration role: tests module-level summary emission consumed by downstream optimizations. Study note: no exact histogram contents are asserted, only presence and structure.

## `sources/llvm-project/clang/test/Refactor/Extract/ExtractExprIntoFunction.cpp`
Purpose: tests `clang-refactor extract` on expressions/statements and validates rejection cases for blank selections, out-of-body code, and too-simple expressions. Important mechanism is `/*range ...*/` test markup plus `CHECK`ed extracted helper signatures and replacements. Integration role: functional test for extract-refactoring selection analysis. Study note: this file documents user-facing diagnostics as much as transformation output.

## `sources/llvm-project/clang/test/Refactor/Extract/ExtractionSemicolonPolicy.cpp`
Purpose: verifies extraction preserves or omits semicolons correctly across declarations, `if`, `switch`, loops, `try/catch`, `do/while`, and odd trailing-semi layouts. Important symbols are many named ranges (`adeclstmt`..`nextract`) and the exact rewritten snippets. Integration role: regression suite for refactoring rewrite policy rather than AST selection itself. Risk/study note: semicolon placement is easy to regress because it mixes syntax classification with source-range heuristics.

## `sources/llvm-project/clang/test/Refactor/Extract/FromMethodToFunction.cpp`
Purpose: tests extracting from inline methods and out-of-line method definitions, including nested class qualification under `MULTIPLE`. Important symbols are range groups `inner` and `outofline`, macro `PREFIX`, and checks that extracted helpers land at the correct enclosing scope. Integration role: validates refactoring placement logic around class contexts. Study note: this file is mainly about insertion location, not capture analysis.

## `sources/llvm-project/clang/test/Refactor/LocalRename/BuiltinOffsetof.cpp`
Purpose: ensures local rename updates identifiers appearing inside `__builtin_offsetof`, including array/field access and macro-expanded `OFFSET_OF_`. Important symbols are fields `field`, `array`, and expected rewritten offsetof expressions. Integration role: refactoring semantic-reference test for nontrivial AST uses. Study note: the subclass case shows inherited field lookup still participates.

## `sources/llvm-project/clang/test/Refactor/LocalRename/Field.cpp`
Purpose: basic field rename test covering both declaration and constructor initializer use. Important symbol is field `Foo` in class `Baz`; output must rename it to `Bar` in the member initializer list too. Integration role: minimal semantic rename regression. Study note: tiny but checks a common non-token-identical reference form.

## `sources/llvm-project/clang/test/Refactor/LocalRename/NoSymbolSelectedError.cpp`
Purpose: verifies `clang-refactor local-rename` emits a clean “there is no symbol at the given location” error for bad selections. Important cases cover direct source location input and `test:`-selection markup. Integration role: command UX/error-path test. Study note: this guards a user-facing failure mode, not a transformation.

## `sources/llvm-project/clang/test/Refactor/LocalRename/QualifiedRename.cpp`
Purpose: tests qualified rename from `foo::A` to `bar::B`, with local namespace uses rewritten minimally and global uses fully qualified. Important symbols are namespaces `foo`, `bar`, class `A`, and the `-old-qualified-name`/`-new-qualified-name` CLI behavior. Integration role: semantic rename across namespace moves. Study note: output intentionally drops redundant qualification inside namespace `bar`.

## `sources/llvm-project/clang/test/Refactor/argument-parsing-error-no-abort.cpp`
Purpose: regression test that unknown CLI arguments produce a normal diagnostic instead of aborting. Important check is exact message for `--nonsense`. Integration role: command-line parser robustness. Study note: extremely small but valuable for tool stability.

## `sources/llvm-project/clang/test/Refactor/source-loc-zero.cpp`
Purpose: verifies `clang-refactor` rejects source selections using 0 for line or column, for both range start and end. Important checks are the exact `-selection` format diagnostic messages. Integration role: input-validation test for command parsing. Study note: tied to regression `#139375`.

## `sources/llvm-project/clang/test/Refactor/tool-apply-replacements.cpp`
Purpose: tests local rename output and in-place application (`-i`) on a temporary copied file. Important flow uses `sed` to strip comments, runs rename on `RenameMe`, then rechecks the modified file content. Integration role: end-to-end replacement application test, not just diagnostic printing. Study note: validates both selection-point and selection-range forms.

## `sources/llvm-project/clang/test/Refactor/tool-common-options.c`
Purpose: verifies invoking `clang-refactor` with no action prints the expected “no refactoring action given” error and supported-actions note. Important content is the diagnostic text itself. Integration role: common CLI UX test. Study note: minimal harness-only file.

## `sources/llvm-project/clang/test/Refactor/tool-selection-option.c`
Purpose: tests verbose display and validation of the `-selection` option, including point selections, explicit ranges, and “file not in target TU” errors. Important symbol is global `test`; the key outputs are normalized selection ranges in verbose mode. Integration role: front-end option plumbing for refactoring tools. Study note: this is about source-location bookkeeping, not rename semantics.

## `sources/llvm-project/clang/test/Refactor/tool-test-support.c`
Purpose: validates the special `test:` selection syntax used by refactoring tests, including unnamed/named groups, offset forms, and range parsing. Important content is a series of `/*range...*/` markers plus verbose output enumerating groups and invoked actions. Integration role: test-framework support rather than product behavior. Study note: many refactoring tests depend on this selection DSL behaving exactly as shown here.

## `sources/llvm-project/clang/test/Rewriter/lit.local.cfg`
Purpose: local lit configuration that disables the rewriter test directory when Objective-C rewriter support is unavailable. Important symbol is `config.root.clang_objc_rewriter`; if false, `config.unsupported = True`. Integration role: test-suite gating. Study note: this is infrastructure, not compiler behavior.

## `sources/llvm-project/clang/test/Rewriter/rewrite-captured-nested-bvar.c`
Purpose: tests Objective-C/C block rewriter handling of nested `__block` captures. Important symbols are nested blocks modifying `BYREF_VAR_CHECK`, `d`, and `e`; `CHECK` looks for generated `__Block_byref_*` wrapper types and capture passing in rewritten C++. Integration role: regression for block-capture rewriting in `-rewrite-objc` mode. Study note: exact rewritten type names are ABI-relevant to the rewriter output.

## `sources/llvm-project/clang/test/Sema/128bitfloat.cpp`
Purpose: target-conditional semantic test for `__float128`, `__ieee128`, and `__ibm128` support. Important configuration uses many triples and `__FLOAT128__`/`__SIZEOF_FLOAT128__`/`__powerpc__` guards; expected diagnostics differ by target and strict-ANSI mode. Integration role: frontend type-availability validation and compatibility with library traits/specializations. Study note: it tests both language acceptance and sensible diagnostics on unsupported targets.

## `sources/llvm-project/clang/test/Sema/128bitint.c`
Purpose: semantic test for `__int128`/`__uint128_t` availability, `__SIZEOF_INT128__`, large literal diagnostics, and some attribute-related parsing on supported targets. Important configuration branches on `HAVE` vs `HAVE_NOT`, with AIX/XCOFF included among supported/unsupported cases. Integration role: target-dependent integer type support in Sema. Study note: the MPI type-tag declarations are present but not actively checked here.

## `sources/llvm-project/clang/test/Sema/2007-10-01-BuildArrayRef.c`
Purpose: regression test that array subscripting through `const` pointers yields read-only lvalues and rejects assignment. Important symbols are `arr[0] = 1` and `fp[0].bar = 1`, both expected errors. Integration role: Sema lvalue/qualification correctness. Study note: simple but it covers both scalar and struct-member array-reference paths.

## `sources/llvm-project/clang/test/Sema/2009-03-09-WeakDeclarations-1.c`
Purpose: validates warnings for inappropriate `weak_import` usage on definitions while allowing it on extern declarations. Important symbols are `ext_weak_import`, `decl_weak_import`, `decl_initialized_weak_import`, `ext_f`, and defined function forms. Integration role: attribute semantic checking on Darwin. Study note: this is warning-oriented, not hard-error behavior.

## `sources/llvm-project/clang/test/Sema/2009-04-22-UnknownSize.c`
Purpose: regression for tentative definition of an incomplete type. Important code is `static struct foo s;` with expected error that the type is never completed. Integration role: completeness checking in Sema. Study note: `struct foo *p = &s;` ensures the tentative definition is actually referenced.

## `sources/llvm-project/clang/test/Sema/2009-07-17-VoidParameter.c`
Purpose: checks rejection of a function parameter declared with typedef’d `void` type. Important symbol is `void (*func_ptr)(vt my_vt);` where `vt` aliases `void`. Integration role: parameter type validation in Sema. Study note: very focused regression for typedef-obscured `void`.

## `sources/llvm-project/clang/test/Sema/2010-05-31-palignr.c`
Purpose: semantic check that `_mm_alignr_epi8` requires a constant immediate. Important configuration includes `<tmmintrin.h>`, vector typedef `vSInt16`, and call `_mm_alignr_epi8(v0, v0, i)` expecting an error. Integration role: builtin intrinsic argument checking on x86. Study note: uses `-ffreestanding` to avoid unrelated environment assumptions.

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_compatible_sme.c`
Purpose: autogenerated no-diagnostics test for ARM SME intrinsics valid in normal, `__arm_streaming`, and `__arm_streaming_compatible` functions requiring ZA state. Important symbols are `svldr_vnum_za`, `svldr_za`, `svstr_vnum_za`, `svstr_za`, `svzero_mask_za`, `svzero_za`, plus function attributes `__arm_inout("za")`. Integration role: AArch64 Sema validation of builtin availability versus function streaming mode. Study note: generated structure implies similar files exist for many intrinsic/property combinations.

## `sources/llvm-project/clang/test/Sema/AArch64/arm_sme_streaming_compatible_sme_AND_sme2.c`
Purpose: autogenerated no-diagnostics test for SME/SME2 intrinsics requiring `zt0` across normal, streaming, and streaming-compatible functions. Important symbols are `svldr_zt`, `svstr_zt`, `svzero_zt` and attributes `__arm_inout("zt0")`, with target features `+sme +sme2`. Integration role: validates builtin gating for the ZT tile state under combined feature sets. Study note: this complements the ZA-focused SME file by covering the SME2-specific resource model.
