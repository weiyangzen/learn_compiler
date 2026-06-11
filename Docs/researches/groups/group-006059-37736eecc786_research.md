## `sources/llvm-project/clang/test/Sema/warn-fortify-source.c`
- Purpose: semantic test for Clang’s fortified builtins/object-size diagnostics around fixed-size buffers, format expansion, and compile-time reachability. It runs in C and C++, with and without `USE_BUILTINS`, and with the experimental constant interpreter.
- Important symbols/config: hand-declared `sprintf`, `memcpy`, `bcopy`, `bzero`; macro-switch between plain `memcpy` and `__builtin_memcpy`; many `expected-warning` annotations exercise `memcpy`, `str*`, `memmove`, `memset`, `snprintf`/`vsnprintf`, `__builtin___sprintf_chk`, and plain `sprintf`.
- Dependencies/integration: relies on Clang test harness `%clang_cc1 -verify` and builtin knowledge of buffer sizes, format widths, NUL-in-format detection, and constant-folded dead code.
- Risks/study notes: tests exact diagnostic wording, so implementation churn can break it; it deliberately includes no-warning cases for unreachable branches and exact-fit copies; C++ template instantiation coverage at the end checks that warnings survive dependent contexts and produce instantiation notes.

## `sources/llvm-project/clang/test/Sema/warn-free-nonheap-object.c`
- Purpose: verifies `-Wfree-nonheap-object` in C for obvious frees of globals, statics, locals, arrays, and struct subobjects.
- Important symbols/config: minimal declarations of `malloc`, `free`, `size_t`; `struct S { int I; char *P; };`; `test()` contains scoped scenarios with positive and negative expectations.
- Dependencies/integration: pure Sema test under `%clang_cc1 -fsyntax-only -verify`; no CFG analysis is expected.
- Risks/study notes: comments explicitly record a known gap: freeing through an alias pointer (`int *P = &I; free(P);`) is not diagnosed because it would require control-flow/dataflow reasoning.

## `sources/llvm-project/clang/test/Sema/warn-free-nonheap-object.cpp`
- Purpose: C++ counterpart for `-Wfree-nonheap-object`, extending coverage to namespace-qualified `std::free`, references, conversion operators, member functions, and temporaries.
- Important symbols/config: custom `std::malloc/std::free`; helper overloads `free_reference` and `std_free_reference`; `struct S` with conversion to `char *`, heap-backed members, and `CFree`/`CXXFree` methods.
- Dependencies/integration: exercises C++11 parsing, overload resolution, implicit conversions, `static_cast<char&&>`, and exact diagnostic spelling differences between `free` and `std::free`.
- Risks/study notes: retains the same control-flow limitation as the C test; it also checks that dereferencing heap-allocated chars passed by reference to `free` is not falsely diagnosed.

## `sources/llvm-project/clang/test/Sema/warn-freestanding-complex.c`
- Purpose: checks that `_Complex` use in freestanding C99 mode emits the expected pedantic extension warning.
- Important symbols/config: single function `foo(float _Complex c)` under `-ffreestanding -pedantic`.
- Dependencies/integration: minimal parser/Sema extension test, no library dependence.
- Risks/study notes: highly targeted wording test; any policy change around freestanding complex support would require updating the expected warning text.

## `sources/llvm-project/clang/test/Sema/warn-gnu-designators.c`
- Purpose: confirms that GNU designator syntax is accepted without diagnostics when `-Wno-gnu-designator` is set.
- Important symbols/config: one aggregate initializer using both old-style `x:17` and range designator `.z [3 ... 5] = 7`; file-level `// expected-no-diagnostics`.
- Dependencies/integration: parser/Sema coverage for GNU initializer extensions.
- Risks/study notes: intentionally tiny regression test; valuable as a “warning suppression still works” guard rather than semantic depth.

## `sources/llvm-project/clang/test/Sema/warn-infinity-nan-disabled-lnx.cpp`
- Purpose: verifies warnings when infinity/NaN semantics are disabled via PowerPC floating-point options and code still references infinity/NaN through macros, builtins, library calls, or `numeric_limits`.
- Important symbols/config: many `%clang_cc1` runs with `-menable-no-infs`, `-menable-no-nans`, `-funsafe-math-optimizations`, and different verify prefixes; defines `NAN`/`INFINITY` via builtins; mocks `std::isinf/isnan/isfinite/isunordered` and `std::numeric_limits`.
- Dependencies/integration: tied to Clang’s target/FP-option semantic checks and macro-expansion-aware diagnostics; distinguishes between `std::numeric_limits` in namespace `std` and unrelated global `numeric_limits`.
- Risks/study notes: the test is sensitive to exact macro provenance and wording like “via a macro”; it also contains typo-like declarations (`isfinte`) but they are irrelevant because only warning behavior matters.

## `sources/llvm-project/clang/test/Sema/warn-infinity-nan-disabled-win.cpp`
- Purpose: same feature area as the Linux-style file, but models Windows macro definitions where `NAN` is derived from `INFINITY`, changing which warnings should fire.
- Important symbols/config: `#define INFINITY ((float)(1e+300 * 1e+300))` and `#define NAN (-(float)(INFINITY * 0.0F))`; same matrix of `-menable-no-infs` / `-menable-no-nans` runs and verify prefixes.
- Dependencies/integration: validates Clang’s ability to attribute warnings through nested macro expansions and distinguish infinity-vs-NaN causes in Windows-style headers.
- Risks/study notes: comments note the intentional coupling of `NAN` to `INFINITY`; this file is mainly about macro-origin diagnostics, not numeric semantics alone.

## `sources/llvm-project/clang/test/Sema/warn-int-in-bool-context.c`
- Purpose: tests `-Wint-in-bool-context` for shifts and enum constants used as boolean conditions or assigned to `_Bool`/`bool`.
- Important symbols/config: macros `SHIFT`, `MM`, `AF`, enum `num`; `test()` covers assignments, `if`, `for`, ternary conditions, and macro suppression cases.
- Dependencies/integration: parser/Sema constant evaluation plus boolean-context warning heuristics; runs in C, C23, and C++.
- Risks/study notes: distinguishes generic shift-to-bool warnings from “always true/false” cases; explicitly avoids warning inside macros for `SHIFT(1, a)`.

## `sources/llvm-project/clang/test/Sema/warn-integer-constants-in-ternary.c`
- Purpose: checks warnings for ternary expressions with integer literal arms that are later converted to boolean and are provably always true.
- Important symbols/config: `TERN(c,l,r)` macro; `test(boolean a)` covers positive, zero, negative-zero, and macro-expanded cases.
- Dependencies/integration: relies on constant evaluation of `?:` result ranges before implicit conversion to `_Bool`/`bool`.
- Risks/study notes: narrow regression test for tautological boolean conversion of ternaries rather than general ternary diagnostics.

## `sources/llvm-project/clang/test/Sema/warn-jump-bypasses-init.c`
- Purpose: verifies C/C++ diagnostics when `goto`, `switch`, or indirect goto bypasses variable initialization, including C++ hard errors vs C compatibility warnings.
- Important symbols/config: separate verify prefixes `c`, `cxx`, `both`, `good`; functions `goto_func_1/2`, `switch_func`, `f`, and `indirect`.
- Dependencies/integration: depends on flow-sensitive jump analysis and language-mode differences; also covers GNU statement expressions and labels-as-values.
- Risks/study notes: comments document a deliberate oddity: statement expressions currently allow undiagnosed jumps past initialization even in C++; indirect goto coverage checks both bypass notes and possible target notes.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-analysis-capture-by.cpp`
- Purpose: broad lifetime-analysis test for `[[clang::lifetime_capture_by(...)]], [[clang::lifetimebound]]`, and inferred dangling-capture diagnostics across scalars, strings, views, pointers, containers, constructors, and temporaries.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; many namespaces isolate scenarios such as `capture_string_view`, `capture_pointer`, `default_arg`, `inferred_capture_by`, `temporary_views`, `on_constructor`, and issue regressions like `GH121391`.
- Dependencies/integration: exercises Clang’s annotation-driven lifetime model plus STL/container special-casing (`std::vector`, `std::optional`, `std::string_view`, custom `[[gsl::Pointer]]` view types, concepts/requires).
- Risks/study notes: several `FIXME` comments identify known misses, especially default-arg temporaries and some CFG-sensitive cases; the file is valuable as a map of intended semantics for capture-by-this, capture-by-global/unknown, and pointer-like container element modeling.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-analysis-nocfg-disabled.cpp`
- Purpose: confirms that without the stronger dangling analysis warning enabled, only classic return-stack-address diagnostics remain, while owner/pointer lifetime warnings are suppressed.
- Important symbols/config: custom `[[gsl::Owner(int)]] MyIntOwner` and `[[gsl::Pointer(int)]] MyIntPointer`; functions `f`, `g`, `h`.
- Dependencies/integration: uses `-Wno-dangling-gsl -Wreturn-stack-address`; checks separation between traditional stack-address diagnostics and newer lifetime analysis.
- Risks/study notes: useful baseline file for feature gating; `g()` and `h()` are explicitly “No warning, it is disabled.”

## `sources/llvm-project/clang/test/Sema/warn-lifetime-analysis-nocfg.cpp`
- Purpose: large coverage file for non-CFG and CFG/tu-enhanced lifetime safety diagnostics over custom owner/pointer types, STL views/iterators, temporaries, lifetimebound calls, and many regression cases.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; verify groups `expected`, `cfg`, `tu`; core modeled types are `MyIntOwner`, `MyIntPointer`, `MyLongOwnerWithConversion`, `MyLongPointerFromConversion`; many namespaces and GH issue reproductions.
- Dependencies/integration: exercises statement-local analysis, CFG analysis, and TU inference together; depends heavily on STL lifetime models (`vector`, `optional`, `unique_ptr`, iterators, `find`, `data`, `any_cast`, range-for, `reference_wrapper`).
- Risks/study notes: the file contains many `FIXME`/`TODO` markers that effectively document current blind spots: nested owners/containers, some global-init cases, reference_wrapper returns, field-granularity precision, and transparent-view modeling. It is the main behavioral spec for current lifetime diagnostics breadth.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-cfg-bailout.cpp`
- Purpose: tests CFG-size bailout behavior for lifetime-safety diagnostics, ensuring simple CFGs are analyzed even under a low `-lifetime-safety-max-cfg-blocks` threshold while more complex cases require the full setting.
- Important symbols/config: two runs, one with `-lifetime-safety-max-cfg-blocks=3`; types `MyObj`, `View`, and functions `single_block_cfg`, `multiple_block_cfg`.
- Dependencies/integration: specifically targets analysis-scaling logic rather than lifetime semantics alone.
- Risks/study notes: diagnostic prefixes `bailout` and `nobailout` encode expected behavior when analysis is skipped vs performed.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dangling-field.cpp`
- Purpose: validates warnings when references/views/pointers escape into object fields during construction or member mutation and outlive the source object.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; covers constructor init lists, assignment in bodies, moved-from params, base-class fields, callable wrappers, and `std::make_unique` TU analysis.
- Dependencies/integration: checks both direct field writes and constructor/member-function patterns; uses `expected` and `tu` verify modes.
- Risks/study notes: several FIXME blocks show missing support for nested field-of-field escapes; ordering of members (`owned` before `view`) is intentionally used to demonstrate safe vs unsafe construction.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dangling-global.cpp`
- Purpose: tests escapes of stack addresses into globals and static storage.
- Important symbols/config: globals `global`, `global_backup`; `ObjWithStaticField::static_field`; functions cover direct store, store-then-clear, and side-effect indirection.
- Dependencies/integration: global/static escape analysis only; no STL requirements.
- Risks/study notes: comment highlights a known miss when the escape is hidden through `save_global()`; the inlined version is used as the positive control.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-dataflow.cpp`
- Purpose: FileCheck-based introspection test for the internal lifetime dataflow engine, verifying emitted facts such as origins, uses, merges, expirations, and escapes.
- Important symbols/config: run with `-mllvm -debug-only=LifetimeFacts`; functions like `return_local_addr`, `loan_expires_cpp`, `overwrite_origin`, `pointer_indirection`, `test_use_lifetimebound_call`, and `test_reference_variable` contain embedded `CHECK` patterns.
- Dependencies/integration: depends on Clang assertions build and exact debug output schema; this is lower-level than ordinary `-verify` tests.
- Risks/study notes: fragile by design because it validates internal representation details; comments identify current limitations such as poor `nullptr` representation and missing propagation across unary `*`.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-fixits.cpp`
- Purpose: checks inference-driven `[[clang::lifetimebound]]` suggestions and autogenerated fix-its for functions/methods whose returns depend on parameters or `this`.
- Important symbols/config: multiple `%clang_cc1` runs including `-fdiagnostics-parseable-fixits` and `-fixit`; FileCheck validates inserted attribute locations; covers free functions, methods, virtuals, templates, default params, arrays, redecls, and trailing return types.
- Dependencies/integration: combines intra-TU inference with fix-it generation; reruns compilation after applying fix-its to ensure the transformed file is warning-clean under `-Werror=lifetime-safety-suggestions`.
- Risks/study notes: comments note current gaps like redecl iteration; this file is the main executable spec for suggestion quality and edit placement, not just warning presence.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-invalidations.cpp`
- Purpose: exhaustive invalidation test suite for iterators, references, views, globals/fields, strings, smart pointers, lambda captures, explicit destruction, and container operations.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; namespace structure groups scenarios such as `SimpleResize`, `InvalidationInLoops`, `ElementReferences`, `InvalidatedField`, `AssociativeContainers`, `lambda_capture_invalidation`, `explicit_destructor`, and `unique_ptr_invalidation`.
- Dependencies/integration: relies on Clang’s container-operation invalidation models for `vector`, `map`, `set`, `flat_map`, `unordered_map`, `string`, `unique_ptr`, plus modeling of lambdas and `std::function`.
- Risks/study notes: many comments mark known limitations, especially field-granularity precision, pointer-to-container placeholders, by-ref capture propagation, and false positives like destroying one member of a multi-member owner. This file is a key reference for the analysis’s invalidation semantics.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-lifetimebound.cpp`
- Purpose: validates `-Wlifetime-safety-lifetimebound-violation`, specifically whether implementations actually preserve lifetimes promised by `[[clang::lifetimebound]]`.
- Important symbols/config: `MyObj` owner, `View` pointer-like wrapper, helper functions `not_lb`, `lb`, `not_lb_view`, `lb_view`; tests free functions, aliases, nested passthroughs, unnamed parameters, redeclarations, implicit `this`, and assignment operators.
- Dependencies/integration: semantic contract checker for lifetimebound rather than dangling-use detection.
- Risks/study notes: warning text is about unverifiable lifetime binding, not immediate dangling; useful to distinguish missing/incorrect annotation propagation from downstream lifetime bugs.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-misplaced-lifetimebound-cross-tu.cpp`
- Purpose: cross-translation-unit diagnostic test for `[[clang::lifetimebound]]` applied only on a definition instead of the visible declaration in a header.
- Important symbols/config: split-file test producing `cross.h` and `cross.cpp`; `header_param` and `HeaderS::header_this` are declared without the attribute and defined with it.
- Dependencies/integration: depends on cross-TU visibility rules and split-file infrastructure.
- Risks/study notes: the warning message is specifically about caller visibility across TUs; this is about annotation placement hygiene, not lifetime semantics of the body.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-misplaced-lifetimebound-intra-tu.cpp`
- Purpose: intra-TU analogue of the previous file, warning when `[[clang::lifetimebound]]` first appears only on a later definition and is invisible to earlier callers/redecls.
- Important symbols/config: covers free functions, methods, template specializations, anonymous-namespace/internal-linkage functions, static functions, friends, and specialization declarations.
- Dependencies/integration: verifies source-order visibility rules within one translation unit.
- Risks/study notes: comments note current diagnostic imperfections for inherited attributes and specialization handling; still valuable as a regression suite for annotation placement diagnostics.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-missing-origin-stats.cpp`
- Purpose: smoke test that `-print-stats -Wlifetime-safety` emits the lifetime-safety missing-origin statistic headers.
- Important symbols/config: only `CHECK` lines for “Missing Origin per QualType” and “per StmtClassName”.
- Dependencies/integration: stats-printing path rather than normal diagnostics.
- Risks/study notes: intentionally minimal; it guards reporting infrastructure existence, not analysis correctness.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-noescape.cpp`
- Purpose: verifies `[[clang::noescape]]` enforcement by warning whenever a noescape parameter is returned, stored, or otherwise escapes.
- Important symbols/config: includes `Inputs/lifetime-analysis.h`; core types `MyObj` and `View`; scenarios cover direct returns, locals, globals, static fields, thread_local, member fields, mixed `noescape`+`lifetimebound`, pointer/ref conversions, lifetimebound/unannotated callees, and lambda capture into `std::function`.
- Dependencies/integration: annotation-aware escape analysis across direct returns and storage writes.
- Risks/study notes: comments record undetected escapes through other parameters and unclear behavior when both `noescape` and `lifetimebound` are present; this file defines current intended enforcement surface for `noescape`.

## `sources/llvm-project/clang/test/Sema/warn-lifetime-safety-suggestions.cpp`
- Purpose: end-to-end suggestion/inference suite for adding `[[clang::lifetimebound]]` in headers and sources, including cross-TU and intra-TU cases and downstream dangling diagnostics that become possible once inference exists.
- Important symbols/config: split-file setup with `test_header.h` and `test_source.cpp`; uses `-flifetime-safety-inference`, TU analysis, and `-fixit`; covers free functions, methods returning `this`/fields, templates, lambdas, constructors capturing parameters, `make_unique`, `new`, arrays, and several negative cases.
- Dependencies/integration: bridges suggestion generation with actual lifetime checking; header declarations are intentionally left unannotated so Clang suggests edits at the correct boundary.
- Risks/study notes: this is the broadest suggestion-spec file and contains many documented gaps, especially around setter-field `lifetime_capture_by(this)` suggestions and some template/specialization nuances. It is useful both for inference behavior and for verifying that inferred annotations unlock real dangling diagnostics.
