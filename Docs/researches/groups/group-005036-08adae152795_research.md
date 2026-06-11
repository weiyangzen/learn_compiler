## `sources/llvm-project/clang/test/Analysis/a_flaky_crash.cpp`
Purpose: rare-crash regression for the static analyzer during diagnostic construction on a temporary `S()` in `true && bar(S())`. Key symbols/config: `S`, `bar(S)`, `foo()`, `expected-warning` on uninitialized `x`, and 256 repeated `%clang_analyze_cc1 -analyzer-checker=core -verify` run lines to amplify flakiness. Integration role: stress-tests analyzer stability rather than semantic depth. Risk/study note: intentionally flaky by comment; failures may indicate earlier latent breakage, not only the latest change.

## `sources/llvm-project/clang/test/Analysis/additive-folding-range-constraints.c`
Purpose: exercises `RangeConstraintManager` handling of additive adjustments that cross overflow boundaries, plus mixed signedness and nine “pinning” cases. Key symbols/config: `UINT_MAX/INT_MAX/INT_MIN`, `clang_analyzer_eval`, `-analyzer-checker=core,debug.ExprInspection`, `eagerly-assume=false`. Integration role: targeted coverage of symbolic range folding and branch refinement paths. Risk/study note: many `UNKNOWN` expectations are intentional precision limits and useful markers for solver behavior.

## `sources/llvm-project/clang/test/Analysis/additive-folding.cpp`
Purpose: broader additive-folding regression suite for simplification/canonicalization, wraparound assumptions, and PR7406 mixed-type crash cases. Key symbols/config: `separateExpressions`, `oneLongExpression`, `mixedTypes`, baseline/adjusted comparison helpers, `mixedWraparound*`, `mixedSignedness*`, `multiplicativeBasicTest`; uses `core,debug.ExprInspection`, `-Wno-tautological-compare`, `eagerly-assume=false`. Integration role: validates symbolic arithmetic normalization before constraint solving. Risk/study note: comments explicitly encode current assumptions such as `-fwrapv`-style wraparound and deliberate `UNKNOWN` results.

## `sources/llvm-project/clang/test/Analysis/additive-op-on-sym-int-expr.c`
Purpose: checks normalization of symbolic `sym +/- const` expressions across casts, signed/unsigned conversions, min-value edge cases, and a crash reproducer. Key symbols/config: `clang_analyzer_dump`, `clang_analyzer_dumpL`, `intMin`, `longMin`, `testInspect`, `testMin`, conversion helpers, `crashTest`; runs with `core,apiModeling,debug.ExprInspection` on `x86_64-unknown-linux-gnu`. Integration role: ensures expression-printing/canonicalization feeds later analysis in stable form. Risk/study note: some cases intentionally preserve non-normalized forms when negation would be unrepresentable.

## `sources/llvm-project/clang/test/Analysis/addrspace-null.c`
Purpose: crash regression for null comparisons involving different pointer address spaces on AMDGPU. Key symbols/config: `DEVICE __attribute__((address_space(3)))`, `fn1`-`fn4`, `AMDGCN_TRIPLE` vs `DEFAULT_TRIPLE`, `expected-no-diagnostics`; uses `core,debug.ExprInspection` with `amdgcn-unknown-unknown`. Integration role: validates analyzer pointer/null logic across generic and non-generic address spaces. Risk/study note: `fn1` and `fn3` are documented former crashers; behavior is target-specific.

## `sources/llvm-project/clang/test/Analysis/aggrinit-cfg-output.cpp`
Purpose: CFG golden test for aggregate initialization with default aggregate-init expansion enabled. Key symbols/config: `StringRef` with default member initializers, `main`, `debug.DumpCFG`, `-analyzer-config cfg-expand-default-aggr-inits=true`, `FileCheck` block contents. Integration role: verifies CFG construction for defaulted aggregate members visible to the analyzer. Risk/study note: highly output-format-sensitive.

## `sources/llvm-project/clang/test/Analysis/allow-equality-of-stack-and-symbolic-ptr.c`
Purpose: regression that the analyzer must not rule out equality between a stack address and an unknown symbolic pointer; also checks `fgets` modeling can take the success branch. Key symbols/config: `opaque_function`, `fgets`, `clang_analyzer_warnIfReached`, POSIX simulator header, `core`, `unix.StdCLibraryFunctions`, `debug.ExprInspection`. Integration role: protects pointer-equality reasoning used by library summaries. Risk/study note: `test_local_not_leaked` explicitly documents a missed optimization rather than a bug.

## `sources/llvm-project/clang/test/Analysis/analysis-after-multiple-dtors.cpp`
Purpose: regression for an exploded-graph loop caused by multiple destructor invocations, which used to stop later analysis. Key symbols/config: local struct `a` containing `Test b, c` inside `foo()`, then `main()` checks uninitialized read of `x`. Integration role: ensures destructor modeling does not poison subsequent functions in the TU. Risk/study note: this is a stability/liveness test more than a destructor correctness test.

## `sources/llvm-project/clang/test/Analysis/analyze-function-guide.cpp`
Purpose: tests user guidance diagnostics for incorrect `-analyze-function` usage in C vs C++, plus behavior when only syntax-only analysis is enabled. Key symbols/config: `fizzbuzz`, multiple `%clang_analyze_cc1` run lines with `FileCheck` prefixes, advice strings about parameter lists and `-analyzer-display-progress`, `debug.DumpDominators` case. Integration role: validates frontend UX around single-function analysis selection. Risk/study note: message wording is effectively pinned here.

## `sources/llvm-project/clang/test/Analysis/analyzeOneFunction.cpp`
Purpose: validates that `-analyze-function` can select a single overloaded C++ method by spelled signature or USR. Key symbols/config: `Window::overloaded(double|char|int)`, `clang_extdef_map`, reachable warning only for `overloaded(int)`. Integration role: checks entry-point resolution and overload discrimination. Risk/study note: the extdef-map line-based checks are brittle if source layout changes.

## `sources/llvm-project/clang/test/Analysis/analyzer-checker-config.c`
Purpose: negative parser test for malformed checker config keys and one valid positive case. Key symbols/config: bad `-analyzer-config` spellings like `unix.mallo:Optimistic=true`, valid `unix.DynamicMemoryModeling:Optimistic=true`, minimal source `# foo`, `FileCheck` for generic `error:`. Integration role: covers checker-option namespace parsing/matching. Risk/study note: source body is intentionally meaningless; the run lines are the real test.

## `sources/llvm-project/clang/test/Analysis/analyzer-checker-option-help.c`
Purpose: snapshot tests for checker-option help output under stable, alpha, and developer visibility modes. Key symbols/config: `-analyzer-checker-option-help{,-alpha,-developer}`, `FileCheck` presence/absence of options like `debug.AnalysisOrder:*` and `optin.cplusplus.UninitializedObject:IgnoreGuardedFields`. Integration role: locks public categorization of checker options. Risk/study note: fragile to help text reclassification.

## `sources/llvm-project/clang/test/Analysis/analyzer-config.c`
Purpose: dumps and pins the analyzer’s default config table. Key symbols/config: `debug.ConfigDumper` and a long `FileCheck` snapshot of defaults spanning CFG, IPA, CTU, checker-specific options, and UI/reporting knobs. Integration role: acts like a default-config ABI test. Risk/study note: high-maintenance but valuable because any default change becomes explicit.

## `sources/llvm-project/clang/test/Analysis/analyzer-display-progress.cpp`
Purpose: tests `-analyzer-display-progress` notes and emitted progress lines for free functions, methods, namespaces, and overloads. Key symbols/config: `clang_analyzer_warnIfReached`, expected `[debug] analyzing from ...` notes, `FileCheck` on `file function : count` output. Integration role: validates user-visible progress reporting and name rendering. Risk/study note: qualification/pretty-print changes will break this quickly.

## `sources/llvm-project/clang/test/Analysis/analyzer-enabled-checkers.c`
Purpose: snapshot of the default enabled-checker list as seen through the driver. Key symbols/config: `%clang --analyze`, `-analyzer-list-enabled-checkers`, long ordered `CHECK` list, trivial `main()`. Integration role: documents default checker policy and driver/analyzer wiring. Risk/study note: churn is expected whenever default checker sets change.

## `sources/llvm-project/clang/test/Analysis/analyzer-list-configs.c`
Purpose: help-text regression for `-analyzer-config-help`, focused on the description of `aggressive-binary-operation-simplification`. Key symbols/config: `%clang_cc1 -analyzer-config-help`, detailed `FileCheck` prose and default false. Integration role: keeps documentation of a core symbolic-arithmetic knob synchronized with implementation. Risk/study note: purely textual, but important for CLI discoverability.

## `sources/llvm-project/clang/test/Analysis/analyzer-note-analysis-entry-points.cpp`
Purpose: verifies source-located notes from `-analyzer-note-analysis-entry-points` for functions, methods, literal operators, lambdas, and dead-store entry points. Key symbols/config: `other()`, `SomeOtherStruct::f`, `operator""_w`, invoked vs non-invoked lambdas, `deadcode.DeadStores`, `debug.ExprInspection`, text output plus strict `FileCheck`. Integration role: tests diagnostic note placement/ranges, not just progress messages. Risk/study note: lambda and operator naming are especially formatter-sensitive.

## `sources/llvm-project/clang/test/Analysis/analyzer-stats.c`
Purpose: tests `debug.Stats` per-function summaries for CFG size, unreachable blocks, sink creation, and exhausted loops. Key symbols/config: `test`, `sink`, `emptyConditionLoop`, `-analyzer-max-loop 4`, regex `expected-warning-re` stats lines. Integration role: exposes coarse analyzer execution metrics in a stable format. Risk/study note: small exploration-strategy changes can alter counts.

## `sources/llvm-project/clang/test/Analysis/analyzer-stats/entry-point-stats.cpp`
Purpose: validates CSV export of entry-point statistics and its schema. Key symbols/config: `dump-entry-point-stats-to-csv="%t.csv"`, `%csv2json`, checked entries for `fib(unsigned int)` and `main(int, char **)`, explicit exclusion of `non_entry_point`. Integration role: locks tooling-facing telemetry fields and ensures only true entry points are emitted. Risk/study note: metric names here are effectively a machine-readable contract.

## `sources/llvm-project/clang/test/Analysis/anonymous-decls.cpp`
Purpose: CFG dump coverage for defaulted anonymous declarations and structured bindings. Key symbols/config: defaulted friend `operator==` in `A`, synthetic names like `function-parameter-0-0` and `decomposition-a-b`, mocked `std` types for range-for decomposition. Integration role: checks how CFG printer names anonymous function params and decomposition temporaries. Risk/study note: comments mark known naming defects; this file partly documents current imperfect behavior.

## `sources/llvm-project/clang/test/Analysis/array-init-loop.cpp`
Purpose: large regression suite for `ArrayInitLoopExpr` modeling across structured bindings, lambda captures, copy/move construction, POD and non-POD arrays, multidimensional arrays, and no-crash cases. Key symbols/config: `S`, `S2`, `S3`, `S5`, `MultiWrapper`, `clang_analyzer_eval`, many `FIXME` notes around lazy compound values. Integration role: stress-tests RegionStore, aggregate transfer, and constructor inlining for array-heavy C++17 code. Risk/study note: several `UNKNOWN` expectations intentionally record current precision gaps rather than desired semantics.

## `sources/llvm-project/clang/test/Analysis/array-punned-region.c`
Purpose: tests struct/array layout reasoning when a struct is reinterpreted as `int *`, including bitfields. Key symbols/config: `BITFIELD_CAST`, `mystruct`, `*((int *)pff + N)` reads, one uninitialized assignment warning. Integration role: validates RegionStore’s punned-region and layout handling across bitfield packing. Risk/study note: dual x86_64/i386 runs acknowledge ABI sensitivity.

## `sources/llvm-project/clang/test/Analysis/array-struct-region.c`
Purpose: broad C regression suite for RegionStore precision with arrays and structs: literal initialization, nested compound literals, struct copies, field-granular invalidation, nested field chains, and array-in-struct copying. Key symbols/config: `S`, `SS`, `ShortString`, `makeS`, `randomInt`, many `clang_analyzer_eval` checks and `FIXME`s. Integration role: core executable spec for non-C++ aggregate region behavior. Risk/study note: the trailing “False positives” section intentionally captures known imprecision around symbolic indices and field chains.

## `sources/llvm-project/clang/test/Analysis/array-struct-region.cpp`
Purpose: C/C++ cross-mode regression for temporary struct regions, immediate field access, operators on returned structs, reference binding, and C++17 aggregate inheritance. Key symbols/config: `struct S`, `getS`, `INLINE` mode, unary operators/methods, `aggregate_inheritance_cxx17`, `flex_array_inheritance_cxx17`. Integration role: ensures rvalue aggregate objects retain field/value identity through calls and operators. Risk/study note: behavior depends on language mode and whether `getS` is inlined; flexible-array inheritance case is stability-only.

## `sources/llvm-project/clang/test/Analysis/array-struct.c`
Purpose: older but wide-ranging smoke/regression tests for array/struct region creation, casts, `alloca`, incomplete types, offsetof-like idioms, invalidation, and temporary-returned structs. Key symbols/config: `struct s`, `s1/s2/s3`, `alpha.core.CastToStruct`, `f` through `f18`. Integration role: covers many foundational RegionStore operations and one cast-to-struct diagnostic. Risk/study note: eclectic by design; some checks target crash avoidance or checker plumbing more than precise dataflow.

## `sources/llvm-project/clang/test/Analysis/asm-goto.cpp`
Purpose: CFG dump regression for GNU `asm goto` with loops, multiple labels, fallthrough, and expression operands. Key symbols/config: `foo`, `bar`, `zoo`, `baz`, `debug.DumpCFG`, `FileCheck` on preds/succs and block bodies for `T: asm goto`. Integration role: validates frontend CFG construction for assembly-driven control flow. Risk/study note: block numbering and edge counts are intentionally pinned.

## `sources/llvm-project/clang/test/Analysis/asm.cpp`
Purpose: tests analyzer interaction with inline asm: conservative invalidation, rvalue output operands, asm-based memcpy modeling, and a void-pointer crash regression. Key symbols/config: `testRValueOutput`, `MyMemcpy`, `clang_analyzer_dump`, `clang_analyzer_dump_ptr`, GNU asm statements. Integration role: ensures asm statements do not crash the engine and invalidate memory in a conservative but consistent way. Risk/study note: precision is intentionally weak; one memcpy-partial-copy case is documented as a FIXME.

## `sources/llvm-project/clang/test/Analysis/assume-controlled-environment.c`
Purpose: verifies that `getenv` results are tainted by default and trusted when `assume-controlled-environment=true`. Key symbols/config: dual run lines, `EXPECT_NO_WARNINGS`, `foo`, `optin.taint`, `debug.TaintTest`. Integration role: tests a config knob that changes the analyzer’s trust boundary for environment data. Risk/study note: small but security-relevant policy surface.

## `sources/llvm-project/clang/test/Analysis/assuming-unsigned-ge-0.c`
Purpose: documents current misleading diagnostic notes for unsigned comparisons against zero. Key symbols/config: `assuming_unsigned_ge_0`, text output, expected notes “Assuming 'arg' is >= 0” and later division-by-zero warning. Integration role: regression for diagnostic text, explicitly capturing a known analyzer limitation. Risk/study note: if note generation is fixed, this test should change rather than the code.

## `sources/llvm-project/clang/test/Analysis/atomics.c`
Purpose: covers current conservative handling of C11 atomic builtins plus two crash/assertion regressions. Key symbols/config: `memory_order`, `RefCountedStruct`, `__c11_atomic_*` calls, `test_atomic_compare`, `test_atomic_gh187925`, `eagerly-assume=false`. Integration role: records that most atomic operations currently invalidate/escape state, leading to `UNKNOWN` rather than precise results. Risk/study note: useful as a map of what is not yet fully modeled.

## `sources/llvm-project/clang/test/Analysis/auto-obj-dtors-cfg-output.cpp`
Purpose: exhaustive CFG golden test for automatic object destructors, temporary lifetime extension, aggregates, jumps, scopes, loops, and exceptions across C++98/C++11 and warning-vs-analyzer CFG flavors. Key symbols/config: class `A`, `cfg-rich-constructors` toggles, many `CHECK/WARNINGS/ANALYZER` prefixes, exceptions enabled. Integration role: a core contract for CFG lifetime semantics consumed by both Sema and the static analyzer. Risk/study note: extremely brittle but high-value; inline `FIXME`s mark known CFG oddities.

## `sources/llvm-project/clang/test/Analysis/base-init.cpp`
Purpose: regression ensuring constructor inlining carries base-class initialization into derived instances. Key symbols/config: `A::A() : x(0)`, derived `B`, `b.getx() == 0`, `c++-inlining=constructors`. Integration role: checks object-state propagation through base initialization. Risk/study note: narrow but important for constructor precision.

## `sources/llvm-project/clang/test/Analysis/bitint-no-crash.c`
Purpose: stability test for `_BitInt` support in analyzer paths. Key symbols/config: global `_BitInt(256) a`, `_BitInt(129) b`, function `c`, `expected-no-diagnostics`, x86_64 triple pin. Integration role: prevents crashes on wide integer types newly supported by the frontend. Risk/study note: no semantic assertions beyond “don’t crash”.

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-common.c`
Purpose: defines default `core.BitwiseShift` checker behavior for negative/oversized right operands, state updates, tracked expressions, and permissive non-pedantic cases. Key symbols/config: many focused helpers, `clang_analyzer_value`, text-output notes, C and C++20 runs with/without `Pedantic=true`. Integration role: main non-pedantic spec for shift diagnostics and note quality. Risk/study note: one compound-range note is explicitly marked as suboptimal.

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-pedantic.c`
Purpose: tests pedantic-mode extensions: negative left operands and concrete signed-left overflow, with C vs pre-C++20 differences. Key symbols/config: `core.BitwiseShift:Pedantic=true`, paired `expected,c` and `expected,cxx` notes. Integration role: locks stricter UB reporting rules beyond the default checker surface. Risk/study note: language-standard differences are deliberate here, especially around the sign bit.

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-sanity-checks.c`
Purpose: sanity/non-crash suite for BitwiseShift, plus documentation examples and one explicit engine limitation around signed arithmetic overflow. Key symbols/config: `shift_unsigned`, `signed_arithmetic_good/bad`, `large_left`, `large_right`, casts from double, `strange_cast`. Integration role: ensures the checker stays quiet on clearly safe code and survives unusual operand widths. Risk/study note: two functions intentionally show current misclassification caused by core engine overflow reasoning.

## `sources/llvm-project/clang/test/Analysis/bitwise-shift-state-update.c`
Purpose: isolates constraint-state refinement produced by the BitwiseShift checker. Key symbols/config: `clang_analyzer_value`, `state_update_generic`, `state_update_exact_shift`, pedantic mode plus `debug.ExprInspection`, `eagerly-assume=false`. Integration role: verifies the checker feeds narrowed ranges (`left >= 0`, `0 <= right < 32`, etc.) back into the engine. Risk/study note: C and C++ differ on max exact shift range, which is encoded here.

## `sources/llvm-project/clang/test/Analysis/block-in-critical-section-inheritance.cpp`
Purpose: regression suite for `unix.BlockInCriticalSection` when mutex methods are inherited, cast through bases, duplicated across multiple base subobjects, or virtually shared. Key symbols/config: mocked `std::mutex` hierarchy, `MyMutex*`, `MutexVirtBase*`, `std::scoped_lock`, many TP/TN functions using `sleep`. Integration role: validates lock-region identity normalization across inheritance shapes. Risk/study note: comments reference past GH bugs and subtle FP/FN failure modes.

## `sources/llvm-project/clang/test/Analysis/block-in-critical-section-nested-namespace.cpp`
Purpose: narrower regression for inherited mutex methods when the base class lives in nested namespace `std::__detail`. Key symbols/config: `std::__detail::__mutex_base`, `std::mutex`, `gh_99628`, `no_false_positive_gh_104241`. Integration role: ensures namespace-qualified implementation-detail bases are still recognized by the checker. Risk/study note: tiny file, but matches real standard-library layouts.

## `sources/llvm-project/clang/test/Analysis/block-in-critical-section.c`
Purpose: no-crash smoke test for the checker on unrelated C code with a function-pointer call. Key symbols/config: global `int (*a)(void);`, function `b() { a(); }`, `expected-no-diagnostics`. Integration role: guards against accidental checker crashes on generic call expressions. Risk/study note: no semantic assertions.

## `sources/llvm-project/clang/test/Analysis/block-in-critical-section.cpp`
Purpose: main functional suite for blocking-call diagnostics inside critical sections for std mutexes, pthread/C11 mutex APIs, recursive/nested locks, interprocedural calls, and RAII wrappers. Key symbols/config: mocked `std::mutex`, `lock_guard`, `unique_lock`, `scoped_lock`, blocking calls `sleep/getc/fgets/read/recv`, `pthread_mutex_*`, `mtx_*`. Integration role: defines modeled lock/unlock APIs and expected path-sensitive warnings. Risk/study note: `pthread_mutex_trylock` false positive is explicitly documented as current imprecision.

## `sources/llvm-project/clang/test/Analysis/blocks-no-inline.c`
Purpose: checks block/closure behavior when interprocedural analysis is disabled. Key symbols/config: `__block int i`, immediately invoked blocks, captured const globals/locals/statics, `ipa=none`, `-fblocks`, `clang_analyzer_eval`. Integration role: shows non-inlined blocks still invalidate mutable captures while preserving known constants. Risk/study note: expectations differ materially from inlined mode by design.

## `sources/llvm-project/clang/test/Analysis/blocks-nrvo.c`
Purpose: no-crash regression for returning a struct from inside a block expression. Key symbols/config: typedef `S`, block in `foo` with `return s;`, `-fblocks`, `expected-no-diagnostics`. Integration role: protects NRVO/return-value plumbing in block contexts. Risk/study note: stability-only.

## `sources/llvm-project/clang/test/Analysis/bool-assignment.c`
Purpose: checker coverage for assignments to real `bool`/`_Bool` vs pseudo-boolean typedefs `BOOL` and `Boolean`, including tainted input. Key symbols/config: `alpha.core.BoolAssignment`, `optin.taint`, `scanf`, many initialization/assignment branches. Integration role: documents current policy that C/C++ bool conversions no longer warn, while 8-bit pseudo-bools still do. Risk/study note: comments note a semantic tradeoff, so this is partly policy lock-in.

## `sources/llvm-project/clang/test/Analysis/bool-increment.cpp`
Purpose: verifies analyzer treatment of `bool` values and deprecated increment operations across older C++ modes. Key symbols/config: repeated `b++` and `++b` cases, equality checks via `clang_analyzer_eval`, C++98/11/14 runs. Integration role: ensures any incremented/nonzero bool remains modeled as `true`. Risk/study note: language legality changed historically, but the analyzer-state expectations are the target here.

## `sources/llvm-project/clang/test/Analysis/bsd-string.c`
Purpose: models BSD `strlcpy`/`strlcat` behavior: overlap, buffer sizes, null args, return lengths, truncation, size-0 cases, and unknown inputs. Key symbols/config: `strlen`, `clang_analyzer_eval`, `unix.cstring.NullArg`, `alpha.unix.cstring`, `debug.ExprInspection`. Integration role: executable spec for nonstandard BSD string summaries. Risk/study note: unknown-size and unknown-pointer cases intentionally remain imprecise.

## `sources/llvm-project/clang/test/Analysis/bstring.c`
Purpose: large C regression suite for memory/string builtins and libc variants (`memcpy`, `mempcpy`, `memmove`, `memcmp/bcmp`, `bcopy`) under normal, builtin, and checked-wrapper spellings. Key symbols/config: `BUILTIN`, `VARIANT`, many overlap/null/OOB/return-value tests, invalidation checks, crash regressions, empty-struct memcpy case. Integration role: primary summary contract for C memory functions. Risk/study note: many checks only require correct diagnostics or invalidation, not exact copied contents; platform-specific ABI notes matter.

## `sources/llvm-project/clang/test/Analysis/bstring.cpp`
Purpose: C++ companion suite focused on STL copy invalidation, `memset` over POD/non-POD and inheritance, placement new, and checker interaction with OutOfBounds vs UninitializedRead. Key symbols/config: mocked system/malloc headers, `std::copy`, `Derived`, `DerivedVirtual`, `memmove_uninit_without_outofbound`, mempcpy variant macros. Integration role: extends buffer-model testing into object-model-heavy C++. Risk/study note: several `FIXME`s show inconsistent fatal-OOB behavior when certain alpha subcheckers are disabled.

## `sources/llvm-project/clang/test/Analysis/bstring_UninitRead.c`
Purpose: dedicated tests for `alpha.unix.cstring` uninitialized-read diagnostics during copies from arrays, subarrays, matrices, and structs, plus crash reductions. Key symbols/config: `memcpy_array_*`, `memcpy_offset_*`, `memcpy_array_from_matrix`, `mempcpy_struct_*`, symbolic `memmove` crash examples. Integration role: isolates `UninitializedRead` behavior from other cstring checks. Risk/study note: struct-wide initialization knowledge is explicitly incomplete.

## `sources/llvm-project/clang/test/Analysis/buffer-overlap-decls.c`
Purpose: no-crash defensive test when the BufferOverlap checker sees incompatible proxy declarations of known libc functions. Key symbols/config: fake `memcpy`, `strcpy`, `strxfrm` taking `int` parameters, incompatible-library-redeclaration warning suppressed. Integration role: ensures signature-based modeling fails safely. Risk/study note: pure robustness coverage.

## `sources/llvm-project/clang/test/Analysis/buffer-overlap.c`
Purpose: tests overlap detection for `sprintf`/`snprintf` across builtin and checked variants, plus an esoteric no-crash `memcpy` case. Key symbols/config: `BUILTIN`, `VARIANT`, `__sprintf_chk`, `__snprintf_chk`, multiple self-overlap formatting cases, `test_memcpy_esoteric`. Integration role: defines how `alpha.unix.cstring.BufferOverlap` handles formatted output APIs and weird pointer values. Risk/study note: coverage is pattern-driven; unusual aliasing beyond these forms is not addressed.
