## `sources/llvm-project/clang/test/Analysis/svalbuilder-rearrange-comparisons.cpp`
Purpose: exhaustive static-analyzer regression suite for `SValBuilder` comparison rearrangement under `aggressive-binary-operation-simplification`. Key setup is the dual RUN matrix over `support-symbolic-integer-casts` and the guarded `#ifndef SUPPORT_SYMBOLIC_INTEGER_CASTS` block, plus `f()/fu()` range assertions that suppress overflow so symbolic rewrites stay valid. Important symbols are `clang_analyzer_denote`, `clang_analyzer_express`, and `clang_analyzer_eval`, used to pin exact symbolic forms for `==`, `<=`, and `<` across same-symbol, different-symbol, signed, and unsigned cases. Integration role: validates solver canonicalization boundaries, especially that unsigned rearrangement is avoided once symbolic integer casts are materialized; risks called out in-file are overflow sensitivity, signed/unsigned type mismatches, and historical crash cases like `unsigned_concrete_int_no_crash`.

## `sources/llvm-project/clang/test/Analysis/svalbuilder-simplify-compound-svals.cpp`
Purpose: checks whether newly learned constraints simplify preexisting compound symbolic expressions with at least three symbols. The functions cover left-associated trees (`x + y + z`, `x - y - z`), right-subtrees (`x + y * z`), `SymInt`-style cases, and a recurring-symbol stress test intended to avoid assertion/crash behavior. Dependencies are only `core` plus `debug.ExprInspection`; `clang_analyzer_eval` and `clang_analyzer_warnIfReached` verify both simplification and reachability. Study note: this file is about propagation of constraints into already-built expression trees, not just initial expression folding.

## `sources/llvm-project/clang/test/Analysis/svalbuilder-simplify-in-evalbinop.cpp`
Purpose: verifies simplification happens inside `evalBinOp` when one operand already has a constrained symbolic value. Both tests use `x = y / 77` followed by `if (y != 77) return;`, then assert `x == 1` with `x` appearing once on the LHS and once on the RHS. Integration role: narrower than the compound-SVal file; it checks the simplification point during binary-op evaluation rather than after separate constraint insertion. Risk focus is asymmetric handling of left vs right operand simplification.

## `sources/llvm-project/clang/test/Analysis/svalbuilder-simplify-intsym.cpp`
Purpose: single regression for simplifying an `IntSym` division expression after constraining its symbolic divisor. `x = 77 / y; if (y != 1) return;` is expected to reduce to `x == 77`, with the comment noting division is an exception to the usual `IntSym` to `SymInt` normalization. Integration role: isolates one operator class that does not follow the common simplification path. Main risk is stale behavior divergence between generic symbolic folding and division-specific handling.

## `sources/llvm-project/clang/test/Analysis/svalbuilder-simplify-no-crash.c`
Purpose: no-diagnostics crash regression ensuring simplification over mixed boolean/integer/bitshift expressions does not assert. `crashing(long a, _Bool b)` exercises `(a & 1 && 0)`, assignment from bitwise result into `_Bool`, then left-shift of that boolean. Dependencies are minimal: `core` and `debug.ExprInspection`, but the test intentionally expects nothing. Study note: this is pure stability coverage, not semantic precision coverage.

## `sources/llvm-project/clang/test/Analysis/switch-basics.c`
Purpose: baseline tests for `ExprEngine::processSwitch`. It covers simple case dispatch, default ordering, infeasible default suppression, complete enum coverage, the known false-positive gap for “all feasible enum cases covered”, empty switches, no-compound-statement syntax, and GNU case ranges. Integration role: validates switch-state splitting and exclusion logic in the core engine. Risks documented in comments are default-branch overexecution for enums and imprecision inside case ranges where no sub-split occurs between individual values.

## `sources/llvm-project/clang/test/Analysis/switch-case.c`
Purpose: broader switch-range test set focused on case ranges, branch reachability, default feasibility, type-mixed ranges, constant switches, and historical OOM behavior on large ranges (`PR16833`). Important symbols are `clang_analyzer_eval` and `clang_analyzer_warnIfReached`, used to assert range refinement after switching on adjusted expressions like `t + 1` or masked values. Integration role: stress-tests `ConstraintManager` plus switch dispatch logic for interval arithmetic and mixed integer literal typing. Risks include intentionally unknown results when bitwise constraints are unsupported and edge behavior around `INT_MIN`/`INT_MAX`.

## `sources/llvm-project/clang/test/Analysis/symbol-escape.cpp`
Purpose: regression that failed evaluations conservatively escape symbols so leak tracking does not lose ownership facts incorrectly. The tests allocate `C` objects, run pointer values through integer reinterpret-cast bitwise ops, then rely on no leak warning or a valid `delete *Baz`. Dependencies are `core` and `cplusplus.NewDeleteLeaks`, with `uintptr_t` casts standing in for opaque pointer arithmetic. Integration role: verifies interaction between symbolic “unknown” results and region escape modeling; risk is false leak reports if escape is not recorded.

## `sources/llvm-project/clang/test/Analysis/symbol-reaper-lambda.cpp`
Purpose: verifies the symbol reaper keeps reference-captured locals alive through lambda modeling. The key detail is the comment that `LambdaExpr` is modeled as a `lazyCompoundVal` of a temporary region containing captures, including the reference to `ref_captured`. Integration role: tests liveness across synthesized closure objects and delayed `operator()` access. Risk: pruning captured regions too early would turn a live reference into garbage and yield spurious diagnostics.

## `sources/llvm-project/clang/test/Analysis/symbol-reaper.c`
Purpose: extensive liveness/reaping tests for symbols referenced through element regions, store keys/values, nested regions, casted loc-as-integer indices, and implicit dereference values. Important hooks are `clang_analyzer_warnOnDeadSymbol`, `clang_analyzer_eval`, and `clang_analyzer_warnIfReached`, which let the file assert exactly when a symbol dies. Integration role: exercises garbage collection behavior in Environment and Store, especially where symbols survive only through indices, fields, or globals. Risks called out by comments include missing death notifications for implicit double-dereference values and nuanced lifetime after global invalidation like `exit()`.

## `sources/llvm-project/clang/test/Analysis/symbol-reaper.cpp`
Purpose: C++-side liveness regression for dead parent regions with live subregions still referenced in the environment. `A::foo()` stores `(x != 0)` into a global, and `test_A/test_B` ensure `a.x` / `b.a.x` remain alive through the call, then die afterward. Integration role: validates region-pruning across method calls and nested aggregate subregions. Study note: the file also exposes a limitation in analyzer expression-eval visibility inside callees, acknowledged by the FIXME.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-assertion.c`
Purpose: regression for an assertion during symbol simplification with mixed-width arithmetic and `eagerly-assume=true`. Global ints/longs are constrained through a sequence of `assert(...)` calls that should simplify without crashing, culminating in a reachable point after `assert(a == 0)`. Integration role: probes solver robustness when equivalences combine `int`, `long`, and zero constants. Risk is solver-internal assertion failure rather than wrong warning output.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-bo-div.c`
Purpose: “don’t crash” test around division embedded in simplification paths with mixed unsigned and short temporaries. `c()` forms `unsigned d = a; --d; short e = b / b - a; ++e; return d <= 0 && e && e;`, expecting no diagnostics. Integration role: protects a binary-operator/division simplification corner on Linux x86_64 typing. Study note: no semantic assertions are made; only stability matters.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-disequality-info.cpp`
Purpose: FileCheck-based inspection of how solver disequality metadata is simplified as constraints eliminate `b` then `c` from `a + b + c != d`. `clang_analyzer_printState()` snapshots are checked for `"disequality_info"` structure before and after simplification. Integration role: validates not only symbolic equivalence classes but also the side-table of disequalities. Risk is stale or unsimplified disequality records after canonicalization, which can poison later reasoning.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-fixpoint-iteration-unreachable-code.cpp`
Purpose: verifies simplification iterates to a fixpoint and can discover contradictions that make paths unreachable. `test_contradiction` deliberately needs multiple rounds after learning `b == 0`; `test_true_range_contradiction` covers a signed/unsigned comparison collapsing to an impossible `unsigned b > UINT_MAX`. Integration role: checks that simplification is iterative, not one-shot. Risk is both missed infeasibility and historical assertions when expensive checks inspect a non-fixed-point state.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-fixpoint-one-iteration.cpp`
Purpose: FileCheck test showing a case where one simplification iteration is sufficient. Starting from `a + b == c`, then constraining `b == 0`, the printed state should rewrite constraints and equivalence classes to `a == c` plus `b == 0`. Integration role: documents expected internal solver state, not just final reachability. Study note: it is useful as the minimal fixpoint baseline against the two-iteration companion test.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-fixpoint-two-iterations.cpp`
Purpose: same state-printing approach as the previous file, but engineered to require two simplification rounds. From `a + b + c == d` and `c + b == 0`, then adding `b == 0`, the solver is expected to derive both `c == 0` and `a == d`. Integration role: validates recursive propagation across multiple constraints and expression layers. Risk is partial canonicalization leaving redundant compound constraints in place.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-nonloc-loc.cpp`
Purpose: crash-regression suite for simplifying comparisons that mix `Loc` and `NonLoc` values through pointer-to-integer casts and many operators. Template helpers instantiate multiplicative, additive, and bitwise ops in both operand orders, then add pointer constraints (`if (p)` / `if (p == (int *)0x1b)`) that force simplification. Integration role: covers a historically fragile boundary between pointer reasoning and integer symbolic algebra. Extra tests check simplification before back-casting integers to pointers and null-deref behavior for `0 + p`.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-reassume.cpp`
Purpose: ensures simplified symbols are re-assumed into the constraint system, not merely rewritten syntactically. Each function constrains `x + y` and then `x`, expecting derived facts about `y` including exact equalities and closed ranges. Integration role: tests the feedback loop from simplification back into range reasoning. Risk is simplification without constraint reapplication, which would leave `clang_analyzer_eval` results at `UNKNOWN`.

## `sources/llvm-project/clang/test/Analysis/symbol-simplification-symplify-results-in-dead-symbol.cpp`
Purpose: no-crash regression when simplification removes symbols and may leave dead-symbol bookkeeping behind. `assert(c == b); assert((c | a) != a); assert(a);` forces simplification over unsigned bitwise expressions. Integration role: checks solver cleanup after symbol elimination. The misspelled filename matches the repository and hints this is a narrow regression artifact rather than a broad behavior test.

## `sources/llvm-project/clang/test/Analysis/symbolcast-floatingpoint.cpp`
Purpose: verifies symbolic floating-point casts are not redundantly layered when storing then loading a casted expression. `double D = n / 30; clang_analyzer_dump(D);` must show one `(double)` cast around the integer division, not nested duplicate casts. Integration role: targets `RegionStore`/symbol-cast interaction rather than arithmetic correctness. The run matrix toggles `support-symbolic-integer-casts`, but expected output is identical.

## `sources/llvm-project/clang/test/Analysis/taint-checker-callback-order-has-definition.c`
Purpose: debug-only taint checker test for callback ordering when the callee has a definition. `fopen` and a defined `fgets` trigger `PreCall` “prepare tainting arg index” lines and `PostCall` “actually wants to taint” lines, with `nested_call()` inside `fgets` guarding against adding taint to nonexistent arguments. Integration role: validates event sequencing in GenericTaintChecker with inlined bodies present. Risk is misordered or duplicated taint application during nested call analysis.

## `sources/llvm-project/clang/test/Analysis/taint-checker-callback-order-without-definition.c`
Purpose: same callback-order verification as the prior file, but with `fgets` only declared, not defined. FileCheck asserts the same `PreCall` then `PostCall` taint-preparation order for `fopen` and `fgets`. Integration role: confirms the checker behaves consistently across modeled external calls and analyzable definitions. Study note: comparing these two files isolates whether inlining affects taint callback sequencing.

## `sources/llvm-project/clang/test/Analysis/taint-diagnostic-visitor.c`
Purpose: text-output diagnostics suite for GenericTaintChecker path notes. It exercises origin notes, propagation notes, and sink notes for `scanf`, `fgets`, `getenv`, tainted array indices, division, VLAs, malloc sizes, and multiple-source/multiple-argument cases. Integration role: validates the diagnostic visitor layer rather than just taint facts, including note placement through branches and propagation chains. Risks are user-facing explanation quality regressions and misattribution when multiple taint sources exist.

## `sources/llvm-project/clang/test/Analysis/taint-dumps.c`
Purpose: verifies `clang_analyzer_printState()` includes tainted symbol dumps. `getchar()` taints `x`, and FileCheck expects a `Tainted symbols:` section with the conjured symbol. Integration role: tests debug-state serialization for taint, useful for checker debugging rather than end-user diagnostics. Dependency surface is minimal: `optin.taint` plus `debug.ExprInspection`.

## `sources/llvm-project/clang/test/Analysis/taint-generic.c`
Purpose: the main C regression corpus for GenericTaintChecker, TaintedDiv, ArrayBound, and config-driven propagation/filter/sink rules. Key configuration is in RUN lines: YAML config selection, VFS overlay for a virtual config path, and negative tests for invalid filenames/YAML/argument numbers. The body covers built-in sources/sinks, string/memory APIs, socket/file/network inputs, exec-family modeling, taint complexity cutoffs, custom configured sources/filters/sinks, and many documented FIXMEs/FNs. Integration role: this is the canonical behavior matrix for taint propagation and diagnostic policy; risks include false positives suppression decisions (`strlen`, `malloc` sizes), pointer-indirection limits, and symbol-complexity thresholds that intentionally stop traversal.

## `sources/llvm-project/clang/test/Analysis/taint-generic.cpp`
Purpose: C++ companion to taint-generic C coverage, focused on namespace/member-function matching in YAML-configured sources, filters, and sinks. It also checks taint behavior for templated sources returning aggregates, and correct handling of `__format__` attributes on free functions, instance methods, and static methods. Integration role: validates that taint configuration matching respects C++ scopes and method signatures instead of just unqualified names. Risks include scope overmatching, underpropagation into aggregates, and misinterpreting format-attribute argument indices for methods.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/argc.c`
Purpose: verifies that with `assume-controlled-environment=false`, `argc` is treated as tainted but still constrained to be at least 1. The test expects a tainted out-of-bounds warning on `v[argc]` while suppressing divide-by-zero on `100 / argc`. Integration role: covers special taint seeding of `main` parameters plus diagnostic-note phrasing. Risk is conflating taintedness with impossible zero ranges.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/envp.c`
Purpose: checks that `envp` entries are tainted in an uncontrolled environment and that propagation through `strncpy`/`strncat` leads to a `system(cmd)` warning. Important detail is note chaining from taint origin in `envp` through destination buffers. Integration role: exercises special handling of `main` environment parameters in plain C signature form. Risk is failure to seed taint for indirect environment strings.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/envp2.c`
Purpose: same as `envp.c` but with `char **argv, char **envp` syntax to ensure alternate pointer declarators are recognized. The behavior and expected notes mirror the previous file. Integration role: guards parsing/signature matching rather than taint semantics. Study note: it confirms the seeding logic is based on semantic signature, not textual spelling.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/invalid.c`
Purpose: negative test ensuring an invalid `main` signature produces compile errors and does not crash the analyzer. The RUN line still enables taint and ArrayBound to verify robustness under malformed entrypoint declarations. Integration role: protects main-parameter special-casing from assuming well-formed signatures. Risk is analyzer-side crash during startup-parameter inspection.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/main_void.c`
Purpose: confirms `int main(void)` does not trigger taint-origin behavior for absent startup parameters. Expected output is no diagnostics despite string operations and `system(cmd)` because no source taint is introduced. Integration role: the control case for the main-parameter taint feature. Study note: useful baseline against the `argv`/`envp` variants.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/simple.c`
Purpose: standard uncontrolled-environment test where `argv[1]` is tainted and propagated into `system(cmd)`. The path notes also verify `argc < 2` false-branch reasoning before use. Integration role: simplest end-to-end test of taint seeding from command-line arguments in C. Risk is missing propagation through copy/concatenation into the sink buffer.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/simple.cpp`
Purpose: C++ version of `simple.c`, plus a negative case proving a class member named `main` does not receive special treatment. Integration role: verifies startup-parameter tainting is restricted to the true translation-unit entrypoint, not arbitrary methods or namespace members. Risk is name-based overmatching. The member-function control case is as important as the positive top-level case.

## `sources/llvm-project/clang/test/Analysis/taint-main-parameters/trusted.c`
Purpose: verifies `assume-controlled-environment=true` suppresses taint seeding for `argc/argv`, so any eventual sink warning must attribute taint to `scanf`, not startup parameters. The test deliberately propagates taint from user input into `filename` and then into `cmd`. Integration role: checks diagnostic origin selection under trusted-environment mode. Risk is stale origin notes still pointing to `argv`.

## `sources/llvm-project/clang/test/Analysis/taint-tester.c`
Purpose: debug checker corpus for `debug.TaintTest`, which emits raw “tainted” warnings on expressions rather than domain-specific sink diagnostics. It covers arithmetic, casts, pointer dereference, struct fields, getenv/stdin/fscanf/getline, standard converters like `atoi`, builtin overflow helpers, and a few known limitations/FIXMEs. Integration role: low-level taint propagation validation independent of GenericTaintChecker’s higher-level sink policies. Risks include incomplete field tainting, symbolic index handling gaps, and incorrect taint invalidation across calls.

## `sources/llvm-project/clang/test/Analysis/taint-tester.cpp`
Purpose: C++ no-diagnostics stability tests for the taint debug checker. It ensures member `getline` is not mistaken for the taint source `getline`, and `snprintf("%p", obj)` on an opaque class does not crash by forcing a load of the pointee. Integration role: guards name matching and opaque-object handling in the taint checker. This file is mostly about avoiding false positives and crashes in C++ dispatch scenarios.

## `sources/llvm-project/clang/test/Analysis/temp-obj-dtors-cfg-output.cpp`
Purpose: very large FileCheck specification for CFG construction differences between warning CFG vs analyzer CFG, `cfg-rich-constructors` on/off, and C++98 vs C++11. Key symbols are tiny classes with conversions/destructors (`A`, `B`, `C`, `D`, `NoReturn`) and many small functions that induce temporaries in binary ops, conditionals, copy-init, reference binding, elision, and noreturn destructor paths. Integration role: this is the structural ground truth for how temporary constructors/destructors are represented in CFG blocks, including block IDs and statement ordering. Risks are CFG shape regressions, destructor sequencing bugs, and divergence between Sema-warning and analyzer-specific CFG flavors.

## `sources/llvm-project/clang/test/Analysis/temp-obj-dtors-option.cpp`
Purpose: focused behavioral test for analyzer option `c++-temp-dtor-inlining`. `S` mutates a referenced `int` in its constructor and destructor; `foo()` observes whether destructor inlining makes `x == 1` provable after `S(x).x += 1`. Integration role: ties a user-facing analyzer option directly to symbolic precision. Risk is silent behavior drift when temporary destructor evaluation is toggled.

## `sources/llvm-project/clang/test/Analysis/template-param-objects.cpp`
Purpose: C++20 regression for non-type template parameter objects of class type. `dumps<Box{6}>` probes current analyzer modeling of template parameter objects and their addresses/fields, while `stable_addresses` records several FIXME-level `UNKNOWN` results that ideally should reflect the standard’s identity guarantees. Integration role: documents current limitations around symbolic representation of template parameter objects. Study note: all interesting results are intentionally imperfect, so this file is more about known gaps than locked-in precision.

## `sources/llvm-project/clang/test/Analysis/templates.cpp`
Purpose: miscellaneous template-analysis regressions covering blocks in templates, non-type template instantiation, static locals in templated blocks, and structural-value template parameters. `array_lengthof` is the main precision check, gated by `c++-template-inlining`. Integration role: ensures template instantiation and optional inlining interact correctly with the analyzer rather than crashing or losing all facts. Risks are coverage loss when template inlining is disabled and structural-value/template-parameter edge cases.

## `sources/llvm-project/clang/test/Analysis/temporaries-callback-order.cpp`
Purpose: callback-order test for `debug.AnalysisOrder` with `Bind` and `RegionChanges` enabled. `seeIfCheckBindWorks()` should emit `Bind` then `RegionChanges`, while `Sub().m()` should only trigger the temporary-object region change. Integration role: validates checker callback sequencing around temporary construction/zero-init. Risk is spurious bind callbacks for temporary-related operations.

## `sources/llvm-project/clang/test/Analysis/temporaries.cpp`
Purpose: broad semantic suite for temporary object handling, lifetime extension, temporary destructors, copy elision, operator arguments, return-value temporaries, no-return destructors, initializer lists, implicit conversions, and CFG-sensitive destructor timing across C++03/11/17 and `cfg-temporary-dtors`. Key helpers are `clang_analyzer_eval`, `clang_analyzer_warnIfReached`, and `clang_analyzer_checkInlined`, plus many small classes whose constructors/destructors mutate state or are `noreturn`. Integration role: this is the main behavioral contract for temporary-object modeling in the analyzer, spanning both precision and soundness/stability. Risks repeatedly noted are unknown results when temp dtors are disabled, unreachable-code handling with noreturn dtors, correct destruction sequencing around logical/conditional operators, and historical crash patterns in loops/default-parameter constructors.

## `sources/llvm-project/clang/test/Analysis/test-after-div-zero.c`
Purpose: checker-specific regression suite for `alpha.core.TestAfterDivZero`, which warns when a value previously used as a divisor is later compared against zero. It covers direct comparisons, negations, pointer indirections, assignments that should suppress warnings, function calls, control-flow patterns, aliases, and inline calls. Integration role: validates taint-like tracking of “used as divisor” metadata across expressions and basic mutations. Risks include false positives after mutation/address escape and known TODO precision gaps in some control-flow cases.

## `sources/llvm-project/clang/test/Analysis/test-include-cpp.cpp`
Purpose: verifies analyzer diagnostics still work correctly through included C++ declarations/definitions. The file defines `TestIncludeClass::test1` and `test2`, both null-dereferencing after including the class declaration header. Integration role: simple include/ODR-style plumbing test for member and static member definitions outside the header. Dependency is the paired header in the prompt.

## `sources/llvm-project/clang/test/Analysis/test-include-cpp.h`
Purpose: minimal header declaring `TestIncludeClass` with one instance method and one static method used by the companion `.cpp` test. Integration role: provides the included declaration context needed to exercise out-of-line method analysis. No analyzer-specific logic exists here; it is purely structural scaffolding.

## `sources/llvm-project/clang/test/Analysis/test-include.c`
Purpose: C include/macro test proving diagnostics attribute through included macros and declarations. It uses `DIVXY` from the header and a local `DIVYX` macro to trigger division-by-zero warnings, plus a null dereference in `test_01`. Integration role: basic preprocessing/inclusion coverage for the analyzer. Risk area is correct diagnostic emission through macro expansion sites.

## `sources/llvm-project/clang/test/Analysis/test-include.h`
Purpose: tiny C header declaring `test_01` and defining macro `DIVXY(X,Y) X/Y` for the inclusion test. Integration role: external macro source used to ensure warnings still surface through included code. No dynamic behavior beyond macro expansion.

## `sources/llvm-project/clang/test/Analysis/test-separate-retaincount.cpp`
Purpose: verifies that disabling one OS X retain-count checker does not disable the other. Separate RUN lines turn off `osx.cocoa.RetainCount` or `osx.OSObjectRetainCount` and expect the corresponding overrelease warning on `CFTypeRef` or `OSObject`. Integration role: tests checker modularity and namespace separation in the `osx` package. Risk is cross-checker coupling where one disable mask suppresses unrelated diagnostics.

## `sources/llvm-project/clang/test/Analysis/test-variably-modified-types.c`
Purpose: regression for call-graph construction through variably modified types. `testVariablyModifiedTypes` declares `int mytype[getArraySize(x)];`, and the analyzer must still visit `getArraySize` and report the null dereference there. Integration role: ensures VLA type evaluation participates in analysis traversal. Risk is silently skipping bugs embedded in size expressions.

## `sources/llvm-project/clang/test/Analysis/this-pointer.cpp`
Purpose: tests that loop widening does not incorrectly invalidate the `this` pointer or object fields. Constructors/methods on `B`, `C`, `D`, and `E` perform loops then assign to members, and all postconditions should remain provable. Integration role: regression around `this` modeling in widened loops and chained method calls, including temporaries passed by value. Risk is treating `this` as an lvalue region subject to invalidation and losing member state.

## `sources/llvm-project/clang/test/Analysis/thread-safety-handle-parenthesis.cpp`
Purpose: thread-safety warning regression ensuring parenthesized access to a `guarded_by` field is treated the same as unparenthesized access. `Baz::protected_num_` is guarded by `lock_`, and both `baz.protected_num_` and `(baz.protected_num_)` should warn when read without holding the mutex. Integration role: syntax-normalization test for the thread-safety analysis front end. Risk is parentheses stripping happening too late or not at all, leading to inconsistent attribute enforcement.
