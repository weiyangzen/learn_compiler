## `sources/llvm-project/clang/test/Analysis/dtor.cpp`
- Purpose: broad destructor-inlining regression suite for the static analyzer, run with `cplusplus`, `unix.Malloc`, `debug.ExprInspection`, and `c++-inlining=destructors`.
- Important symbols: `A`, `SmartPointer`, `Subclass`, `MultipleInheritance`, `SmartPointerMember`, `IntWrapper`, many namespace-scoped scenarios (`DestructorVirtualCalls`, `LifetimeExtension`, `NoReturn`, `PseudoDtor`, `TypeTraitExpr`), plus custom `operator new/delete`.
- Integration/risk notes: exercises destructor effects on null dereference, use-after-free, double free, virtual dispatch during teardown, array invalidation, lifetime extension, explicit destructor calls, noreturn destructors, incomplete-type delete, type traits, concrete-int locations, and overridden allocation APIs; several comments document past analyzer blind spots or crash cases.

## `sources/llvm-project/clang/test/Analysis/dtors-in-dtor-cfg-output.cpp`
- Purpose: CFG dump test for destructor ordering, using `debug.DumpCFG` plus `FileCheck`.
- Important symbols: `A`, virtual-base classes `B`/`C`, `TestOrder`, and `TestArray`; `CHECK` lines assert emitted CFG elements like member and base destructors.
- Integration/risk notes: validates final destructor sequencing for members, bases, virtual bases, and zero-length arrays; this is structural coverage for CFG generation rather than bug finding.

## `sources/llvm-project/clang/test/Analysis/dump_egraph.c`
- Purpose: tests JSON-ish exploded-graph dump content via `-analyzer-dump-egraph`.
- Important symbols: `foo`, null pointers `x`/`y`, literal `'\x13'`; `CHECK` patterns assert program points, statement metadata, pretty-printing, and report flags.
- Integration/risk notes: covers serialization shape for graph nodes, source locations, sink/report markers, and non-null `program_state`; useful when changing ExprEngine dump formatting.

## `sources/llvm-project/clang/test/Analysis/dump_egraph.cpp`
- Purpose: C++ exploded-graph dump regression test, especially constructor contexts and conjured symbols.
- Important symbols: `S`, `T`, `foo`; `CHECK` patterns inspect location contexts for constructing `T t`, member construction of `s`, object clusters, and dynamic type entries for `new S`.
- Integration/risk notes: ensures dumping null-statement-conjured symbols and constructor-specific metadata does not crash and remains stable enough for `FileCheck`.

## `sources/llvm-project/clang/test/Analysis/dynamic-cast.cpp`
- Purpose: dynamic-cast modeling suite with `core` and `debug.ExprInspection`, `ipa=none`.
- Important symbols: hierarchy `A/B/C/BB/M`, many `test*` functions covering successful casts, failed casts, reference casts, `void*` casts, and symbolic cases.
- Integration/risk notes: verifies when the analyzer can prove a cast non-null versus must preserve both paths; comments explicitly record known false positives/negatives, especially around symbolic regions and heap-allocated objects.

## `sources/llvm-project/clang/test/Analysis/egraph-asm-goto-no-crash.cpp`
- Purpose: no-crash test for GNU `asm goto` in the analyzer.
- Important symbols: `testAsmGoto`, `clang_analyzer_warnIfReached`, inline `asm goto` with labels `label1`/`label2`.
- Integration/risk notes: expected-no-diagnostics; comments mark current reachability imprecision, so the value here is parser/CFG/engine robustness rather than correctness.

## `sources/llvm-project/clang/test/Analysis/element-region-address-space.c`
- Purpose: regression test for address-space-aware `ElementRegion` handling on `amdgcn`.
- Important symbols: `ADDRESS_SPACE_32BITS`, `ADDRESS_SPACE_64BITS`, `test`, custom `memcpy`, global `n`, `avoid_cstring_checker_crash`.
- Integration/risk notes: ensures equality comparisons and cstring checker logic tolerate non-default pointer address spaces without crashing.

## `sources/llvm-project/clang/test/Analysis/elementtype.c`
- Purpose: small canonical-type regression for `ElementRegion`.
- Important symbols: typedef `ADDED_OBJ`, array `ao`, field access `ao[0]->type`.
- Integration/risk notes: checks that typedef canonicalization does not confuse region typing; no diagnostics are expected or checked directly.

## `sources/llvm-project/clang/test/Analysis/embed.c`
- Purpose: C23 `#embed` support test in the analyzer.
- Important symbols: `SelfBytes[]`, `clang_analyzer_dump_ptr`, `clang_analyzer_dump`.
- Integration/risk notes: validates that embedded file bytes become analyzable array elements with stable region/extracted-value modeling; first byte of the source file is expected as `47`.

## `sources/llvm-project/clang/test/Analysis/end-function-return-stmt.cpp`
- Purpose: tests `debug.AnalysisOrder:EndFunction` metadata about whether an end-of-function `ReturnStmt` is recoverable.
- Important symbols: `noReturnStmt`, `dtorAfterReturnStmt`, `endsWithReturnStmt`, and destructor-bearing `S`.
- Integration/risk notes: distinguishes ordinary trailing `CFGStmt` from `CFGAutomaticObjDtor` endings; this is about end-of-function bookkeeping, not diagnostics.

## `sources/llvm-project/clang/test/Analysis/engine/gh151711.cpp`
- Purpose: regression for GH-151711 around unary type traits on VLA types.
- Important symbols: `gh151711`, `sizeof(int[i++])`, `__datasizeof` in C++, `_Countof` in C.
- Integration/risk notes: expected result is `Unknown`; the key risk is failed assertions in the expression engine when these traits inspect VLA types.

## `sources/llvm-project/clang/test/Analysis/engine/replay-without-inlining.c`
- Purpose: verifies analyzer replay path when a timed-out/inlined path must be re-executed without inlining.
- Important symbols: packet-like structs `Hdr`, `Hdr2`, `Info`, `IB`; helpers `gb`, `getID`, `getH`, `readILBM`, `bitmapImageRepFromIFF`.
- Integration/risk notes: `pic.usedtobeundef.w` is initialized before complex/inlined parsing; final read must not warn as undefined after fallback analysis.

## `sources/llvm-project/clang/test/Analysis/enum-cast-out-of-range.c`
- Purpose: C coverage for `optin.core.EnumCastOutOfRange`.
- Important symbols: `enum En_t`, typedef’d anonymous enum `TD_t`, helper `set`, `flag_enum` example `FlagEnum`.
- Integration/risk notes: tests sparse enumerator sets, notes tracking, expression provenance through calls, ignored unused-expression cases, and exemption of `flag_enum` enums.

## `sources/llvm-project/clang/test/Analysis/enum-cast-out-of-range.cpp`
- Purpose: C++ coverage for enum-cast range checking across scoped/unscoped and fixed/unspecified underlying types.
- Important symbols: four enum families, bit-field carrier `S`, range-constrained inputs, empty enums, `WidgetKind`, `FlagEnum`.
- Integration/risk notes: covers `static_cast` and C-style cast diagnostics, symbolic-range pruning, bit-field assignment, zero-init of empty enums, doc-example behavior, and `[[clang::flag_enum]]` suppression.

## `sources/llvm-project/clang/test/Analysis/enum.cpp`
- Purpose: analyzer handling for `enum class` conversions and switch robustness.
- Important symbols: `Foo`, `EnumBool`, `testCasting`, several `switch` functions, casts from `nullptr`/pointer integers.
- Integration/risk notes: verifies correct symbolic relation between enum and underlying integer values and avoids crashes in boolean-enum switch handling.

## `sources/llvm-project/clang/test/Analysis/equality_tracking.c`
- Purpose: large regression suite for equality/disequality/range propagation with `eagerly-assume=false`.
- Important symbols: many `test*` functions around `(a - b) == 0`, equality classes, promotion/downcast cases, pointer equalities, point deletions, and huge disequality elimination macros.
- Integration/risk notes: exercises the constraint manager’s equivalence classes, range intersection, infeasible-constraint avoidance, and known limitations around promotions and casts.

## `sources/llvm-project/clang/test/Analysis/errno-notes.c`
- Purpose: note-quality test for `unix.Errno` diagnostics with textual output.
- Important symbols: `ErrnoTesterChecker_setErrnoCheckState`, `something`, `printf`, tests for undefined read and overwrite paths.
- Integration/risk notes: focuses on explanatory notes such as assumed return values and branch choices, not just warning presence.

## `sources/llvm-project/clang/test/Analysis/errno-options.c`
- Purpose: option-specific test for `unix.Errno:AllowErrnoReadOutsideConditionExpressions=false`.
- Important symbols: `ErrnoTesterChecker_setErrnoIfError`, uses of `errno` in ternaries, assignments, expressions, and returns.
- Integration/risk notes: confirms that with the option disabled, non-conditional reads are still treated as unsafe undefined reads.

## `sources/llvm-project/clang/test/Analysis/errno-stdlibraryfunctions-notes.c`
- Purpose: checks interaction notes between POSIX stdlib modeling and `errno`.
- Important symbols: `access`, `clang_analyzer_warnIfReached`, success/failure path tests.
- Integration/risk notes: validates that modeled success makes `errno` undefined, while modeled failure constrains `errno != 0`, and that emitted notes explain both facts.

## `sources/llvm-project/clang/test/Analysis/errno-stdlibraryfunctions.c`
- Purpose: behavioral suite for `unix.StdCLibraryFunctions` + `apiModeling.Errno` + `unix.Errno`.
- Important symbols: POSIX APIs such as `send`, `lseek`, `mkstemp`, `mkdtemp`, `getcwd`, `execv`, `popen`, `pclose`, `realpath`.
- Integration/risk notes: confirms per-API errno contracts on success/failure, including pointer aliasing/typedef cases; useful when editing stdlib summaries or errno-state invalidation.

## `sources/llvm-project/clang/test/Analysis/errno.c`
- Purpose: core `errno` state-model test suite across initialization, assignment, invalidation, check-state protocols, and condition reads.
- Important symbols: `ErrnoTesterChecker_*` helper APIs, `something`, `printf`, many `testErrnoCheck*` functions.
- Integration/risk notes: distinguishes undefined `errno`, required-vs-optional checking after in-band/out-of-band failures, invalidation by calls, and the default permissiveness for non-conditional reads.

## `sources/llvm-project/clang/test/Analysis/eval-predefined-exprs.cpp`
- Purpose: predefined-expression evaluation test (`__func__`, `__FUNCTION__`, `__PRETTY_FUNCTION__`, MS extensions).
- Important symbols: template `func`, ordinary `foo`, class `A` ctor/dtor, dependent template member `dependent`.
- Integration/risk notes: verifies exact string-region materialization for normal functions, templates, constructors, destructors, and MS ABI spellings; dependent functions must stay unanalyzed.

## `sources/llvm-project/clang/test/Analysis/exercise-ps.c`
- Purpose: crash/robustness exerciser for miscellaneous problematic program states.
- Important symbols: `f1` string copy loop, typedef-heavy `f2`, `__builtin_alloca` in `f3`, `__builtin_bit_cast` in `f4`.
- Integration/risk notes: covers undeclared `memcpy` notes, uninitialized reads through untyped regions, and a GH-94496-style `bit_cast` index case where the analyzer should degrade to `Unknown` instead of crashing.

## `sources/llvm-project/clang/test/Analysis/explain-svals.c`
- Purpose: tests textual explanations from `debug.ExprInspection` for C values and regions.
- Important symbols: `clang_analyzer_explain_int`, `_voidp`, `_S`, global `glob`, struct `S`.
- Integration/risk notes: checks phrasing for globals, arguments, parameter fields, and pointer-to-parameter regions; useful when changing explainer wording.

## `sources/llvm-project/clang/test/Analysis/explain-svals.cpp`
- Purpose: broader C++ `clang_analyzer_explain` suite for regions, strings, extents, heap, compound values, temporaries, and `this`.
- Important symbols: nested struct `S`, `clang_analyzer_getExtent`, `conjure`, `conjure_S`, anonymous-namespace class `C`, constructor tests, lambdas.
- Integration/risk notes: validates stable human-readable explanations for deep region paths, conjured symbols, heap segments, temporaries, local/statics/globals, `alloca`, and top-level/non-top-level contexts.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/dynamic_types.cpp`
- Purpose: HTML/dot rewriter test for dynamic type tables in exploded-graph output.
- Important symbols: trivial `struct S`, `new S`, `CHECK` rows for `HeapSymRegion` and dynamic type `S`.
- Integration/risk notes: ensures the post-processor preserves and renders dynamic-type metadata.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/escapes.c`
- Purpose: rewriter regression for escaped strings and expression rendering.
- Important symbols: `foo` string literal with hex escapes, binary op `1 | 2`.
- Integration/risk notes: checks both store rendering of escaped string contents and expression pretty-printing in generated HTML tables.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/initializers_under_construction.cpp`
- Purpose: verifies rewriter output for constructor initialization records.
- Important symbols: `A`, `B` with member `a`, test constructing `B b`.
- Integration/risk notes: specifically checks “construct into member variable” rows for objects under construction.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/l_name_starts_with_l.cpp`
- Purpose: regression for dot/rewriter handling of `\l`-like sequences in file names and string literals.
- Important symbols: `__FILE__`, `"string\\literal"`, filename intentionally starts with `l`.
- Integration/risk notes: protects against GraphViz/HTML escaping bugs where `\l` is interpreted as left-justified line breaks.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/lit.local.cfg`
- Purpose: local lit configuration for exploded-graph-rewriter tests.
- Important symbols: sets `config.test_format`, adds `%exploded_graph_rewriter` substitution pointing at `utils/analyzer/exploded-graph-rewriter.py`, and allows `.dot` suffixes.
- Integration/risk notes: this file wires the test harness; failures here would break the whole subdirectory’s custom command resolution.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/macros.c`
- Purpose: tests source-location rendering for macro spelling vs expansion.
- Important symbols: `NULL` macro, `foo`, `CHECK` expectations on spelling location links.
- Integration/risk notes: line numbers at the top are intentionally fragile because the output is checked against exact macro-expansion coordinates.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/objects_under_construction.cpp`
- Purpose: rewriter test for temporary materialization/elision and local construction records.
- Important symbols: `S`, `test`, `S s = S();`.
- Integration/risk notes: validates the “Objects Under Construction” table shows materialized temporary, constructor elision, and final local-variable construction entries.

## `sources/llvm-project/clang/test/Analysis/exploded-graph-rewriter/win_path_forbidden_chars.cpp`
- Purpose: Windows-specific regression for path sanitization in rewriter input.
- Important symbols: `__FILE__`, verbose rewriter invocation, expected `"file": "scratch space"`.
- Integration/risk notes: ensures angle brackets from synthesized locations do not surface as forbidden Windows path characters during output handling.

## `sources/llvm-project/clang/test/Analysis/exploration_order/noexprcrash.c`
- Purpose: compares `unexplored_first` vs `dfs` path exploration on a problematic GNU `?:` expression.
- Important symbols: typedef `b`, function `c`, `clang_analyzer_eval(x)`.
- Integration/risk notes: verifies no crash and documents strategy-dependent imprecision; this is both a robustness and exploration-order sensitivity test.

## `sources/llvm-project/clang/test/Analysis/exploration_order/prefer_unexplored.cpp`
- Purpose: ensures unexplored-first strategies find loop-contained null dereferences with the expected note path.
- Important symbols: `coin`, `foo`, `foo2`, `bar`, `bar2`.
- Integration/risk notes: tests scheduler behavior rather than checker semantics; the exact chosen branches are part of the expected text output.

## `sources/llvm-project/clang/test/Analysis/expr-inspection-printState-diseq-info.c`
- Purpose: `clang_analyzer_printState` JSON regression for disequality classes.
- Important symbols: `test_disequality_info`, symbolic expressions `e1`, `e2`, `b1 != c0`.
- Integration/risk notes: checks emitted `disequality_info` normalization and class membership after arithmetic simplification.

## `sources/llvm-project/clang/test/Analysis/expr-inspection-printState-eq-classes.c`
- Purpose: print-state regression for equivalence classes.
- Important symbols: `test_equivalence_classes`, conditions `a + b != c`, `a != d`, `b != 0`.
- Integration/risk notes: expects one disequality class and one equivalence class, showing that arithmetic constraints update symbolic equalities.

## `sources/llvm-project/clang/test/Analysis/expr-inspection.c`
- Purpose: self-test for the debug expression-inspection checker in C.
- Important symbols: dump/type/state/reach-count builtins, `foo`, struct `S`, `test_field_dumps`.
- Integration/risk notes: checks textual dumps, loop visit counting, full JSON program-state output, and field-region pretty-printing.

## `sources/llvm-project/clang/test/Analysis/expr-inspection.cpp`
- Purpose: self-test for C++ symbolic-expression labeling via `clang_analyzer_denote` / `clang_analyzer_express`.
- Important symbols: template overloads, invalid declarations to trigger diagnostics, `foo(int x, unsigned y)`.
- Integration/risk notes: validates user-facing symbolic rendering, argument checking, and behavior with/without symbolic integer cast support.

## `sources/llvm-project/clang/test/Analysis/exprwithcleanups-lifetime-marker-cfg.cpp`
- Purpose: CFG-lifetime test for materialization temporary expressions collected in `FullExprCleanup`.
- Important symbols: `TrivialDtor`, `NonTrivialDtor`, `foo`, `bar`, functions `f` and `g`.
- Integration/risk notes: checks lifetime-marker collection points for temporaries in calls and default arguments when `cfg-lifetime=true`.

## `sources/llvm-project/clang/test/Analysis/fields.c`
- Purpose: field/bitfield modeling suite with `core`, `alpha.core`, and `debug.ExprInspection`.
- Important symbols: bitfield types `bf`, `Bits`, `InnerBits`, struct `Point`, `testLazyCompoundVal`, `testBitfields`, `testTruncation`.
- Integration/risk notes: covers pointer arithmetic on fields, lazy compound values, nested bitfield initialization/garbage tracking, and a known truncation-modeling limitation.

## `sources/llvm-project/clang/test/Analysis/find-binop-constraints.cpp`
- Purpose: regression suite for discovering/reusing constraints on compound binary expressions.
- Important symbols: `test_*` functions over `x + y`, `x % y`, deeper sums, equivalence updates, contradictions, deferred contradiction.
- Integration/risk notes: stresses binop canonicalization, commutativity, height-2 expression trees, and contradiction discovery after later simplification.

## `sources/llvm-project/clang/test/Analysis/fixed-address-notes.c`
- Purpose: textual diagnostics for `optin.core.FixedAddressDereference`.
- Important symbols: fixed integer-pointer casts, function-returned `-1`, volatile suppressions.
- Integration/risk notes: checks note chains explaining how a fixed address reached a dereference, while preserving suppression for volatile pointees and still allowing `core.NullDereference`.

## `sources/llvm-project/clang/test/Analysis/fixed-point.c`
- Purpose: no-crash coverage for APSInt typing on fixed-point and saturated fixed-point casts/shifts.
- Important symbols: `_Accum`, `_Fract`, `_Sat` variants, enum `Kind`.
- Integration/risk notes: this is purely type-system robustness under `-ffixed-point`; no diagnostics are expected.

## `sources/llvm-project/clang/test/Analysis/flexible-array-member.cpp`
- Purpose: C++ placement-new/destructor modeling over a zero-length flexible-array member.
- Important symbols: `S` with static counters `c`/`d`, `Flex { int length; S contents[0]; }`, `flexibleArrayMember`.
- Integration/risk notes: checks construction order, per-element field values, manual destruction, and final destructor-count accounting across raw `operator new/delete`.

## `sources/llvm-project/clang/test/Analysis/flexible-array-members.c`
- Purpose: extent modeling for flexible array members across C/C++ and `-fstrict-flex-arrays` modes.
- Important symbols: `clang_analyzer_getExtent`, `alloca`, `malloc`, incomplete arrays, zero-length arrays, single-element arrays, packed structs.
- Integration/risk notes: validates extent math for base objects and trailing arrays, including under-allocated bases and strict-vs-loose FAM interpretation.

## `sources/llvm-project/clang/test/Analysis/flexignore.c`
- Purpose: tests suppression of diagnostics in files recognized as flex-generated unless configured otherwise.
- Important symbols: marker comment “A lexical scanner generated by flex”, `clang_analyzer_warnIfReached`.
- Integration/risk notes: default run expects no diagnostics; alternate run with `ignore-flex-generated-files=false` must report reachability.

## `sources/llvm-project/clang/test/Analysis/fread.c`
- Purpose: detailed modeling suite for `fread`/`fgetc` in `unix.Stream` and taint propagation.
- Important symbols: `FILE *fp = fopen(...)`, many region-shape tests (`read_one_byte*`, `random_access_read*`, `compound_read*`, large/partial/unaligned reads).
- Integration/risk notes: covers initializedness and taint of read buffers, region invalidation complexity thresholds, symbolic counts, partial-element reads, and several documented FIXME precision gaps.

## `sources/llvm-project/clang/test/Analysis/free.c`
- Purpose: C invalid-`free` diagnostics suite for `unix.Malloc`.
- Important symbols: freeing locals, statics, constants, labels, functions, `alloca`, blocks, globals, parameters, and unknown pointer expressions.
- Integration/risk notes: checks both high-level user warnings and lower-level non-heap-object wording; dual RUN lines ensure behavior is stable under optimistic dynamic memory modeling.

## `sources/llvm-project/clang/test/Analysis/free.cpp`
- Purpose: C++ counterpart of invalid-`free` coverage, including `std::free`.
- Important symbols: namespace `std`, lambda-to-function-pointer cases, many cast combinations around struct field `S::p`.
- Integration/risk notes: validates same ownership diagnostics for both unqualified and namespace-qualified frees and confirms the checker does not overfire on integer-cast pointer roundtrips.

## `sources/llvm-project/clang/test/Analysis/ftime-trace-bind.cpp`
- Purpose: verifies `-ftime-trace` emits `RegionStoreManager::bindArray` scopes.
- Important symbols: nested array initializer `arr[2][2][2]`, JSON formatting through Python, `FileCheck` on trace detail strings.
- Integration/risk notes: tests performance instrumentation granularity, not analyzer warnings.

## `sources/llvm-project/clang/test/Analysis/ftime-trace-no-init.cpp`
- Purpose: no-crash regression for `-ftime-trace` with an empty anonymous struct global.
- Important symbols: `struct {} a;`.
- Integration/risk notes: tied to GH-139779; ensures trace generation does not assume normal initialization metadata exists.

## `sources/llvm-project/clang/test/Analysis/ftime-trace-removeDead.cpp`
- Purpose: checks that `ExprEngine::removeDead` appears in time-trace output.
- Important symbols: simple `coin` loop and `x / y` division-by-zero bug.
- Integration/risk notes: the diagnostic is incidental; the real contract is presence of a remove-dead timing scope.

## `sources/llvm-project/clang/test/Analysis/ftime-trace.cpp`
- Purpose: broader `-ftime-trace` coverage for per-function, report-flush, work-item, checker-hook, and checker-callback timing records.
- Important symbols: `f`, division-by-zero report, multiple `CHECK` prefixes on trace JSON.
- Integration/risk notes: guards analyzer performance-report schema and naming conventions.

## `sources/llvm-project/clang/test/Analysis/fuchsia_handle.cpp`
- Purpose: comprehensive ownership analysis suite for `fuchsia.HandleChecker`.
- Important symbols: handle annotations (`ZX_HANDLE_ACQUIRE`, `RELEASE`, `USE`, `ACQUIRE_UNOWNED`), Zircon-like APIs, `HandleStruct`, RAII wrappers, escape helpers.
- Integration/risk notes: exercises leak, double-release, use-after-release, unowned-handle misuse, struct/field tracking, operator argument indexing, escaping rules, and RAII suppression; comments note some nondeterminism and open design questions.

## `sources/llvm-project/clang/test/Analysis/fuchsia_lock.c`
- Purpose: lock-ordering/state analysis for `alpha.fuchsia.Lock`.
- Important symbols: spin locks and sync mutex APIs, `bad*` and `good*` scenarios.
- Integration/risk notes: checks double-lock, double-unlock, trylock handling, and LIFO unlock order; this is stateful protocol verification for Fuchsia-style lock APIs.

## `sources/llvm-project/clang/test/Analysis/fuchsia_lock_impl.c`
- Purpose: no-crash/no-diagnostic test when the analyzer sees a local implementation of `spin_trylock`.
- Important symbols: `spin_trylock`, `getCond`, global `mtx`, `no_crash`.
- Integration/risk notes: ensures the checker tolerates modeled lock APIs even when a function body is present in-TU.

## `sources/llvm-project/clang/test/Analysis/func-mapping-test.cpp`
- Purpose: tests `clang_extdef_map` symbol collection from source and AST files.
- Important symbols: exported function `f`, globals `x`, `s`, `sf`, `arr`, `u`, static data member `SStatic::a`, lambda conversion operators in `G`.
- Integration/risk notes: validates which definitions are externally mapped in C++ linkage terms and that anonymous/static cases do not crash or over-collect.

## `sources/llvm-project/clang/test/Analysis/func.c`
- Purpose: function-pointer calling semantics test.
- Important symbols: `f`, `g`, `f2`, `f3`, and null-pointer call cases.
- Integration/risk notes: verifies that calling through a function pointer constrains it non-null on the live path and that definite null calls are diagnosed as fatal.

## `sources/llvm-project/clang/test/Analysis/getline-alloc.c`
- Purpose: ownership modeling around `getline`/`getdelim` reallocating buffers.
- Important symbols: `tmpfile`, `getline`, `getdelim`, `alloca`, invalid function-pointer-as-buffer case.
- Integration/risk notes: checks double-free after reallocation, invalid deallocation of alloca-backed buffers, invalid initial buffers, leak detection in looped use, and stack/static buffer misuse.

## `sources/llvm-project/clang/test/Analysis/getline-cpp.cpp`
- Purpose: ensures the Malloc/Unix modeling for POSIX `getline` does not collide with C++ `std::getline`.
- Important symbols: `std::string`, `std::getline(std::cin, ...)`.
- Integration/risk notes: expected-no-diagnostics; this is a namespace/signature disambiguation regression.

## `sources/llvm-project/clang/test/Analysis/getline-unixapi-invalid-signatures.c`
- Purpose: verifies signature-based robustness of `getline`/`getdelim` modeling against mismatched declarations.
- Important symbols: compile-time test modes `TEST_CORRECT`, `TEST_GETLINE_*`, `TEST_GETLINE_GH144884`.
- Integration/risk notes: only correctly shaped declarations should trigger semantic warnings like “Size pointer might be NULL”; unrelated overloads or malformed prototypes must not crash or misfire.

## `sources/llvm-project/clang/test/Analysis/getline-unixapi.c`
- Purpose: main semantic suite for `getline`/`getdelim` Unix API modeling.
- Important symbols: `getline`, `getdelim`, `clang_analyzer_eval/dump_*`, many buffer/size-state scenarios, loop and EOF handling.
- Integration/risk notes: checks null pointers, undefined size, undersized buffers, post-POSIX-2018 null-buffer allowance, return-value ranges, buffer/state mutation, and size constraints derived from successful calls.

## `sources/llvm-project/clang/test/Analysis/gh-issue-89185.c`
- Purpose: regression for GH-89185 on binding label addresses.
- Important symbols: `binding_to_label_loc`, `char *b = &&MyLabel`, dereference of `b`.
- Integration/risk notes: ensures the analyzer diagnoses dereferencing a label address and treats the path as fatal/unreachable afterward.

## `sources/llvm-project/clang/test/Analysis/global-region-invalidation-errno.c`
- Purpose: invalidation behavior for `errno` after system/internal calls.
- Important symbols: `fscanf`, `stdin`, `foo`, `errno`.
- Integration/risk notes: verifies that once globals are invalidated, prior `errno` constraints should not be reused to prove division-by-zero bugs.

## `sources/llvm-project/clang/test/Analysis/global-region-invalidation.c`
- Purpose: global-region invalidation rules for system headers, user calls, taint, const globals, and recursive static initialization.
- Important symbols: `size_rdar9373039`, `stdinTest`, const globals `x`, `y`, `ptr`, `x2`, recursive `Function1/Function2`.
- Integration/risk notes: distinguishes mutable globals from immutable/const ones, ensures system calls don’t invalidate everything, and checks static locals aren’t spuriously reinitialized on recursion.

## `sources/llvm-project/clang/test/Analysis/globals-are-not-always-immutable.c`
- Purpose: explicit test that only truly immutable globals retain constraints across global invalidation.
- Important symbols: `errno`, `my_const_user_global`, `my_mutable_user_global`, `my_const_system_global`, `my_mutable_system_global`.
- Integration/risk notes: shows `errno` and mutable globals become `UNKNOWN` after `invalidate_globals()`, while const globals keep their constraints.

## `sources/llvm-project/clang/test/Analysis/globals.c`
- Purpose: extent modeling for arrays with redeclarations.
- Important symbols: `extern_redecl`, `tentative_redecl`, `direct_decl`, `clang_analyzer_getExtent`.
- Integration/risk notes: verifies final array extents resolve correctly regardless of declaration style.

## `sources/llvm-project/clang/test/Analysis/globals.cpp`
- Purpose: C++ constant-global propagation and redeclaration tracking.
- Important symbols: many `const` global pointer/integer forms, casted pointer constants, structs with const pointer members, `ext_int`, `update_original_declaration`.
- Integration/risk notes: checks null-dereference reasoning through constant globals and that assignments through redeclarations update the original symbol state.

## `sources/llvm-project/clang/test/Analysis/gmalloc.c`
- Purpose: GLib allocator/free modeling under `unix.Malloc`.
- Important symbols: `g_malloc*`, `g_try_malloc*`, `g_realloc*`, `g_free`, `g_memdup`, `g_strconcat`.
- Integration/risk notes: covers double-free, use-after-free, leak detection across realloc-like calls, and transfer/use of GLib-allocated strings and copied structs.

## `sources/llvm-project/clang/test/Analysis/gtest.cpp`
- Purpose: `apiModeling.google.GTest` modeling test for assertion macros.
- Important symbols: simplified `testing::AssertionResult`, `AssertHelper`, macros `EXPECT_TRUE`, `ASSERT_TRUE`, `ASSERT_FALSE`.
- Integration/risk notes: verifies assertions constrain symbolic state, fatal assertions terminate paths, and symbolic bool pointers/references do not crash modeling.

## `sources/llvm-project/clang/test/Analysis/handle_constructors_for_default_arguments.cpp`
- Purpose: documents current analyzer limitations around constructors used in default arguments.
- Important symbols: `init_with_list`, `init_in_body`, `init_default_member`, `called_*`, `top_*`.
- Integration/risk notes: many checks intentionally allow both `TRUE` and `FALSE`; the file is mainly a gap/expected-improvement map for default-argument construction semantics.

## `sources/llvm-project/clang/test/Analysis/handle_constructors_with_new_array.cpp`
- Purpose: constructor modeling for scalar and array `new`, including `new[]`.
- Important symbols: three init styles, `test_automatic`, `test_dynamic`, `test_automatic_aggregate`, `test_dynamic_aggregate`.
- Integration/risk notes: validates that constructors of array elements are modeled similarly to automatic objects and scalar heap objects.

## `sources/llvm-project/clang/test/Analysis/hangs.c`
- Purpose: stress file for formerly hanging symbolic-expression patterns.
- Important symbols: deeply nested `f(...)` chains, repetitive `x += y` / bitwise `&=` growth, `assert`.
- Integration/risk notes: protects against symbolic blowup and solver hangs; the final contradictory range check in `produce_an_exponentially_exploding_symbol_3` records current imprecision.

## `sources/llvm-project/clang/test/Analysis/html-diag-singlefile.c`
- Purpose: regression for single-file HTML output behavior on multi-file diagnostics.
- Important symbols: includes `html-diag-singlefile.h`, `main`, `CHECK` for “Path diagnostic report is not generated.”
- Integration/risk notes: confirms `html-single-file` does not attempt unsupported cross-file path rendering.

## `sources/llvm-project/clang/test/Analysis/html-diag-singlefile.h`
- Purpose: header-side bug source for the single-file HTML regression.
- Important symbols: inline `f` with null dereference.
- Integration/risk notes: the warning is intentionally in the header to force cross-file diagnostic behavior.

## `sources/llvm-project/clang/test/Analysis/html-diags-analyze-headers.c`
- Purpose: checks HTML report generation when header analysis is enabled.
- Important symbols: includes `html-diags-analyze-headers.h`; RUN line uses `-analyzer-opt-analyze-headers`.
- Integration/risk notes: this is a harness-level test that a report file is emitted for header-originated bugs.

## `sources/llvm-project/clang/test/Analysis/html-diags-analyze-headers.h`
- Purpose: header wrapper that routes into a macro-expanded bug in another header.
- Important symbols: includes `html-diags-multifile.h`, `test_call_macro`, `has_bug(0)`.
- Integration/risk notes: creates a header-based cross-file path to validate HTML output under header analysis.

## `sources/llvm-project/clang/test/Analysis/html-diags-multifile.c`
- Purpose: multifile HTML-report smoke test.
- Important symbols: `CALL_HAS_BUG`, `test_call_macro`.
- Integration/risk notes: verifies a cross-file/macro-expanded bug still produces an HTML report directory entry.

## `sources/llvm-project/clang/test/Analysis/html-diags-multifile.h`
- Purpose: header containing the actual bug used by multifile HTML tests.
- Important symbols: `DEREF(p)`, `has_bug`.
- Integration/risk notes: minimal cross-file null-deref source for HTML path generation.

## `sources/llvm-project/clang/test/Analysis/html-diags.c`
- Purpose: generic HTML and `html-single-file` output smoke test, including relative-path execution.
- Important symbols: `DEREF`, `has_bug`, `CALL_HAS_BUG`, `test_call_macro`.
- Integration/risk notes: mostly guards report generation against crashes when macros and relative output paths are involved.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/control-arrows.cpp`
- Purpose: validates SVG control-arrow rendering in HTML path diagnostics.
- Important symbols: `dereference`, `foobar`, specific `CHECK` counts for arrow paths and `arrowIndices`.
- Integration/risk notes: ensures only control-flow arrows get rendered as SVG paths while control-note bubbles remain in the HTML narrative.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/counter.c`
- Purpose: regression for `__COUNTER__` stability in HTML re-lexing.
- Important symbols: `foo`, `bar`, `__COUNTER__`.
- Integration/risk notes: confirms re-lexing does not monotonically keep advancing counters across separate reports, even though the current values are still offset from the ideal.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/notes-links.cpp`
- Purpose: checks note hyperlinks in HTML diagnostics for `UninitializedObject`.
- Important symbols: `struct A`, uninitialized fields `a` and `b`, constructor call `A a(0)`.
- Integration/risk notes: verifies links point to actual note anchors and do not generate a bogus self-link for the “Note:” row.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/goto.c`
- Purpose: relevant-lines extraction test for a path containing `goto`.
- Important symbols: `goto_test`, label `mylabel`, null dereference at return.
- Integration/risk notes: `CHECK` asserts exact per-line relevance map embedded in the HTML report JS.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/header.h`
- Purpose: helper header for relevant-lines multifile macro tests.
- Important symbols: macro `deref(X)`, function `helper`.
- Integration/risk notes: provides both header-executed control flow and macro expansion sites for downstream report mapping.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/macros_same_file.c`
- Purpose: relevant-lines mapping for macro expansion within the same file.
- Important symbols: `deref(X)`, `f`, null pointer `x`.
- Integration/risk notes: checks that both control-flow and macro-expansion lines are preserved in the report’s relevance map.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/multifile.c`
- Purpose: relevant-lines mapping across source and included header.
- Important symbols: includes `header.h`, passes null `p` into `helper`.
- Integration/risk notes: expected map includes both the source file and header file IDs/lines.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/multiline_func_def.c`
- Purpose: relevant-lines extraction for a multiline function signature.
- Important symbols: `f(int coin, int paramA, int paramB)`, null dereference branch.
- Integration/risk notes: checks that relevant-line highlighting includes split signature lines as part of the executed context.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/notexecutedlines.c`
- Purpose: path-insensitive relevant-line inclusion.
- Important symbols: `f`, unused/never-executed arithmetic on `zzz`.
- Integration/risk notes: ensures the warning line still appears in `relevant_lines` even if it was not on an executed path.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/simple_conditional.c`
- Purpose: baseline relevant-lines test for a simple null-deref branch.
- Important symbols: `f`, `if (coin)`, `int *x = 0`.
- Integration/risk notes: minimal control-flow mapping sanity check.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/switch.c`
- Purpose: relevant-lines mapping for `switch` with explicit `case C` bug.
- Important symbols: enum `E`, `switch (input)`, null `x`.
- Integration/risk notes: verifies switch-control lines and the selected case body are marked relevant.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/switch_default.c`
- Purpose: relevant-lines mapping for `switch` with bug in `default`.
- Important symbols: enum `E`, `switch (input)`, default arm returning `*x`.
- Integration/risk notes: complements the previous file by exercising default-edge relevance.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/synthesized_body.cpp`
- Purpose: relevant-lines mapping involving a synthesized library body (`std::call_once`-style template).
- Important symbols: fake `std::once_flag`, `std::call_once`, `deref`, `call_deref_once`.
- Integration/risk notes: ensures relevant-line tracking includes user code participating in synthesized-body analysis.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/relevant_lines/unused_header.c`
- Purpose: ensures unrelated included headers do not pollute relevant-line maps.
- Important symbols: includes `header.h`, local bug in `f`, unrelated `v`.
- Integration/risk notes: report should only mention lines from the actually used source path.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/td-hotfix.c`
- Purpose: HTML layout regression for the end-of-path event block.
- Important symbols: `foo`, uninitialized local `a`, call `bar(a)`.
- Integration/risk notes: `CHECK` focuses on HTML table structure/navigation arrows around the terminal diagnostic bubble.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/variable-popups-macro.c`
- Purpose: tests popup suppression inside macro spellings in HTML reports.
- Important symbols: macro `MACRO`, `foo2`, local `b`.
- Integration/risk notes: current UI deliberately avoids variable popups inside macros; the test locks that behavior in.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/variable-popups-multiple.c`
- Purpose: HTML variable-popup rendering with multiple observations of the same variable.
- Important symbols: loop index `i`, `foo`, `bar(a)`.
- Integration/risk notes: expects popup history rows for multiple path points (`2.1`, `4.1`) on the same variable token.

## `sources/llvm-project/clang/test/Analysis/html_diagnostics/variable-popups-simple.c`
- Purpose: basic variable-popup rendering test.
- Important symbols: `foo2`, local `b = 1`, branch `if (b)`.
- Integration/risk notes: verifies a simple popup is attached to the variable token with its known value.

## `sources/llvm-project/clang/test/Analysis/implicit-ctor-undef-value.cpp`
- Purpose: diagnostics for uninitialized field copying through implicit and explicit copy constructors.
- Important symbols: namespaces `implicit_constructor`, `explicit_constructor`, `base_class_constructor`; classes `C`, `D`, helper `S`.
- Integration/risk notes: checks that implicit-copy diagnostics name the destination field and that nested/base implicit constructors produce a clear call chain.

## `sources/llvm-project/clang/test/Analysis/incorrect-checker-names.cpp`
- Purpose: ensures certain diagnostics are attributed to the modern checker name `core.StackAddressEscape`.
- Important symbols: `stack_addr_escape_base`, global `p`, `f0`.
- Integration/risk notes: guards diagnostic naming and note text after checker refactors; regular compiler warnings still coexist.

## `sources/llvm-project/clang/test/Analysis/index-type.c`
- Purpose: array-bound arithmetic regression for index-width handling on 32-bit and 64-bit targets.
- Important symbols: huge arrays, `UINT_MAX`, `ULONG_MAX`, `memcpy`, global `buf`.
- Integration/risk notes: ensures internal index calculations don’t overflow narrower types and cause false bounds warnings or crashes.

## `sources/llvm-project/clang/test/Analysis/indirect-goto-basics.c`
- Purpose: core modeling test for GNU computed `goto`.
- Important symbols: `goto_known_label_*`, `goto_symbolic`, `goto_nullpointer`, `goto_undefined`, helper `select`.
- Integration/risk notes: checks exact dispatch when the label target is known, over-approximation for symbolic targets, and current missing diagnostics for null/undefined indirect-goto targets.

## `sources/llvm-project/clang/test/Analysis/infeasible-crash.c`
- Purpose: no-crash regression when branching from an already infeasible state.
- Important symbols: struct `b`, global `c`, `invalidate`, arithmetic on `f`/`g`, `memmove`.
- Integration/risk notes: comments document the contradictory parent constraints; `memmove` previously crashed because both true/false states were null.

## `sources/llvm-project/clang/test/Analysis/infeasible-sink.c`
- Purpose: tests that children of an infeasible state are marked sinks and do not continue exploration.
- Important symbols: `test1`, `test2`, `clang_analyzer_warnIfReached`, contradictory arithmetic/range conditions.
- Integration/risk notes: relies on current solver weaknesses to manufacture infeasible parent states; some tests may need updating if the solver improves.

## `sources/llvm-project/clang/test/Analysis/initialization.c`
- Purpose: initialization/constant-array modeling suite with `core.uninitialized.Assign`.
- Important symbols: zero-initialized unions/structs, multiple global arrays with designated initializers, incomplete-array redeclarations, negative/out-of-range indexing.
- Integration/risk notes: checks zero-fill semantics for static storage and designated initializers, plus undefined/uninitialized behavior for invalid indices; one FIXME notes missing precision for uninitialized global arrays without explicit initializers.
