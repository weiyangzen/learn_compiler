## `sources/llvm-project/clang/test/Analysis/scopes-cfg-output.cpp`
Purpose: golden CFG dump for `debug.DumpCFG` with `-analyzer-config cfg-scopes=true`, validating that scope markers, implicit destructors, and scope exit ordering appear in CFG blocks. Important symbols are `A`, `UV`, `getX()`, and the many `test_*` functions covering arrays, nested blocks, `if`/`while`/`do`/`for`, `goto`, `switch`, range-for, cleanup attributes, and destructor sequencing. Integration role is broad regression coverage for CFG construction under C++ lifetime/control-flow features; main risk is brittleness because block numbering and exact dump text are tightly coupled to CFG implementation details.

## `sources/llvm-project/clang/test/Analysis/security-deprecated-buffer-handling-report-modes.c`
Purpose: checks `security.insecureAPI.DeprecatedOrUnsafeBufferHandling` report gating across `gnu99`/`gnu11`, `ReportMode`, and Annex K macros. Important symbols are the `%{ReportMode}` and `%{EnableAnnexK}` lit substitutions plus `memcpy`, `memset`, and `memmove` calls expected to warn only in selected modes. Integration role is policy/config validation rather than path analysis; study note: it specifically guards “actionable” behavior when Annex K secure replacements are visible.

## `sources/llvm-project/clang/test/Analysis/security-syntax-checks-no-emit.c`
Purpose: negative test proving Linux suppresses insecure-randomness syntax checks that depend on Apple APIs like `arc4random`. Important symbols are declared random-family functions and `test_rand()` with only `no-warning` expectations. Integration role is platform filtering for `security.insecureAPI`; risk is accidental checker broadening across targets.

## `sources/llvm-project/clang/test/Analysis/security-syntax-checks.c`
Purpose: regression for `security.insecureAPI` on builtin libc entry points, especially that builtin spellings don’t crash and still map to the insecure API diagnostics. Important symbols are `__builtin_strncpy`, `__builtin_memset`, `__builtin_memcpy`, `__builtin_sprintf`, `__builtin_fprintf`, gated by `__STDC_VERSION__ > 199901`. Integration role is builtin-to-checker name normalization; risk is C standard version gating drifting from diagnostic policy.

## `sources/llvm-project/clang/test/Analysis/self-assign.cpp`
Purpose: exercises self-assignment and self-move paths under core/cplusplus/unix.Malloc, showing current analyzer behavior on copy/move assignment bugs. Important symbols are `StringUsed`, `StringUnused`, `strdup/free`, `clang_analyzer_eval`, and the assignment operators that intentionally free then reuse or leak state. Integration role is path-sensitive alias reasoning for `rhs == *this`; study note: `StringUnused` documents a known leak-checker limitation via `FIXME`.

## `sources/llvm-project/clang/test/Analysis/setgid-setuid-order-notes.c`
Purpose: bugpath-note regression for `security.SetgidSetuidOrder`, checking not just warnings but note placement across branches and helper calls. Important symbols are `setuid`, `setgid`, `getuid`, `getgid`, and helper wrappers `f_setuid`/`f_setgid`. Integration role is diagnostic storytelling for the checker; risk is note churn if path pruning or call-note generation changes.

## `sources/llvm-project/clang/test/Analysis/setgid-setuid-order.c`
Purpose: semantic coverage for the `setuid(getuid())` before `setgid(getgid())` anti-pattern, plus reset/non-reset cases. Important symbols are the full uid/gid API family (`set[e|re|res][ug]id`), helpers returning other values, and cases around error checks, unknown calls, and `AT_FDCWD`-style exceptions not applicable here. Integration role is state tracking across privilege-drop sequences; study note: several comments document intentional non-coverage and future clang-tidy ideas.

## `sources/llvm-project/clang/test/Analysis/short-circuiting-eval.cpp`
Purpose: verifies divide-by-zero reasoning survives nested short-circuit boolean expressions, ternaries, and GNU statement expressions. Important symbols are the `div0*` functions and `core.DivideZero`; some cases also expect “expression result unused” warnings from statement expressions. Integration role is expression-evaluation correctness in the CFG/exploded graph; risk is regressions in short-circuit simplification.

## `sources/llvm-project/clang/test/Analysis/show-checker-list.c`
Purpose: checks checker-list presentation for stable, alpha, and developer visibility modes. Important configuration is the matrix of `-analyzer-checker-help*` flags and `CHECK-*` prefixes around `core.DivideZero`, `debug.ConfigDumper`, and hidden alpha checkers like `alpha.cplusplus.IteratorModeling`. Integration role is CLI/help surface stability; risk is mostly naming/category drift.

## `sources/llvm-project/clang/test/Analysis/silence-checkers-and-packages-core-all.cpp`
Purpose: validates `silence-checkers` when targeting a whole package (`core`) or selected checkers, and verifies bad names hard-fail. Important symbols are the divide-by-zero and null-deref probes plus `CHECK-CHECKER-ERROR`/`CHECK-PACKAGE-ERROR`. Integration role is analyzer configuration parsing and warning suppression routing; study note: compiler warnings still appear, analyzer reports should not.

## `sources/llvm-project/clang/test/Analysis/silence-checkers-and-packages-core-div-by-zero.cpp`
Purpose: narrower suppression test showing `silence-checkers=core.DivideZero` silences only that checker, not `core.NullDereference`. Important symbols are the same two probe functions as above. Integration role is per-checker suppression precision.

## `sources/llvm-project/clang/test/Analysis/silence-checkers.cpp`
Purpose: broader suppression matrix across packages (`unix`) and individual checkers (`deadcode.DeadStores`). Important dependencies are `system-header-simulator-cxx.h`, `unix.Malloc`, and `cplusplus.NewDelete`; the file checks that suppressing `unix` does not suppress `cplusplus.NewDelete`. Integration role is package scoping and enabled-checker labeling in diagnostics; risk is cross-package suppression bugs.

## `sources/llvm-project/clang/test/Analysis/simple-stream-checks.c`
Purpose: functional regression for `alpha.unix.SimpleStream` on `FILE *` lifecycle misuse. Important symbols are `fopen`, `fclose`, `fputs`, `fputc`, `exit`, escape channels (`myfclose`, global assignment), and simulated system-header helpers. Integration role is lightweight resource-state tracking for streams; study notes: it distinguishes true escapes from benign string APIs and invalidation through a struct passed to a system-header function.

## `sources/llvm-project/clang/test/Analysis/sizeofpack.cpp`
Purpose: tiny regression that `sizeof...(N)` is concretely evaluated in templates. Important symbols are `foo<int... N>()`, `clang_analyzer_eval`, and C++14 mode. Integration role is constant folding / template instantiation support in the analyzer.

## `sources/llvm-project/clang/test/Analysis/smart-ptr-text-output.cpp`
Purpose: text-output and note-tag regression for `alpha.cplusplus.SmartPtr` with move modeling enabled. Important symbols are `std::unique_ptr`, `A`, `StructWithSmartPtr`, `std::make_unique`, `std::make_unique_for_overwrite`, and many note expectations around default-null, reset, release, swap, move, and branch assumptions. Integration role is bugpath quality for smart-pointer nullness; risk is high brittleness because note-interestingness and path notes are part of the oracle.

## `sources/llvm-project/clang/test/Analysis/smart-ptr.cpp`
Purpose: main semantic suite for smart-pointer modeling, including nullness, moves, swaps, `get()`, invalidation via calls, comparisons, liveness, and stream overload behavior. Important symbols are `std::unique_ptr`, analyzer debug hooks, pass-by-ref/pointer helpers, comparison tests, and C++20 ostream cases. Integration role is core model soundness for `alpha.cplusplus.SmartPtr` and interaction with `cplusplus.Move`/`core`; study note: multiple `FIXME`s mark intentionally incomplete destructor, interestingness, and move-path handling.

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-adjustment.c`
Purpose: verifies solver simplification correctly adjusts associated ranges after substituting concrete values into symbolic expressions. Important symbols are `clang_analyzer_warnIfReached`, `clang_analyzer_eval`, and cases where `c + b` plus branch assumptions collapse to precise ranges or contradictions. Integration role is range-constraint solver correctness; key risk is unsound simplification or nontermination.

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-bool.cpp`
Purpose: minimal regression that converting a pointer SVal to `bool` simplifies to a concrete true value. Important symbols are reference `x`, pointer `p = &x`, `bool b = p`, and `clang_analyzer_dump`. Integration role is symbolic simplification across implicit pointer-to-bool casts.

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-concreteint.c`
Purpose: focused solver test for simplifying symbolic equalities down to concrete integers and recognizing feasible vs infeasible states. Important symbols are the two `test_simplification_to_concrete_int_*` functions. Integration role is contradiction detection after chained assumptions.

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-no-crash.c`
Purpose: crash-only regression ensuring solver simplification handles odd mixed arithmetic/bitwise expressions in loops. Important symbols are static globals `a`, `b`, `c`, helper `f`, and infinite loop `g`. Integration role is robustness against pathological symbolic forms rather than diagnostics.

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-no-crash2.c`
Purpose: another crash-only regression from a referenced bug, covering divisions and comparisons on expressions derived from symbolic arithmetic. Important symbols are globals `a,b,c,d` and function `f()`. Integration role is solver robustness on combined multiplication/division simplification.

## `sources/llvm-project/clang/test/Analysis/solver-sym-simplification-with-proper-range-type.c`
Purpose: checks that when a symbol is simplified, the new range is typed according to the simplified symbol, not the pre-simplification casted expression. Important symbols are `a1`, `b1 = (unsigned)a1 + c`, and the assertion `a0 - b0 != 0`. Integration role is type-correct range assignment in equivalence tracking; risk is signed/unsigned confusion.

## `sources/llvm-project/clang/test/Analysis/split_analyze.c`
Purpose: ensures analysis tolerates OpenMP 6.0 `#pragma omp split counts(...)` loops without crashing or spurious diagnostics. Important configuration is `-fopenmp -fopenmp-version=60` and checker `core.builtin`. Integration role is parser/CFG compatibility with newer OpenMP loop forms.

## `sources/llvm-project/clang/test/Analysis/stack-addr-ps.c`
Purpose: exercises `core.StackAddressEscape` in C for returned locals, parameters, compound literals, `alloca`, blocks, and pointer-to-pointer leaks. Important symbols include `f1/f2/f3`, block-return cases, `top_level_leaking`, nested caller/callee propagation, and a final no-crash case with a symbol lacking an origin region. Integration role is both warning quality and checker robustness; study note: diagnostics intentionally overlap CSA and compiler `-Wreturn-stack-address` styles.

## `sources/llvm-project/clang/test/Analysis/stack-addr-ps.cpp`
Purpose: extensive C++ stack-escape suite covering references, temporaries, lambdas, nested aggregates, arrays, globals/statics/params, and direct/indirect leaks through many container shapes. Important symbols are the many `leaking_via_*` namespaces plus analyzer dumps for origin-region limitations. Integration role is deep coverage of origin tracking and caller-variable wording; risks include known false negatives across heap/invented-pointer crossings and early-reclaim limitations explicitly documented.

## `sources/llvm-project/clang/test/Analysis/stack-block-returned.cpp`
Purpose: targeted Objective-C blocks/C++ reference test for returning a block that lives on the stack. Important symbols are `__block int i`, reference binding `qq`, and returned `bptr`. Integration role is stack-escape diagnosis for block objects, not general control flow.

## `sources/llvm-project/clang/test/Analysis/stack-frame-context-revision.cpp`
Purpose: regression for stack-frame identity after `StackFrame` profile gained `blockCount()`, preventing false UAF across loop iterations. Important symbols are `SmarterPointer`, `Node`, and the `while (N)` delete/traverse loop. Integration role is memory-region identity correctness in repeated calls through reinterpret/static casts.

## `sources/llvm-project/clang/test/Analysis/stackaddrleak.c`
Purpose: older C-focused stack-leak regression set for globals, `alloca`, multiple globals, integer casts of stack addresses, lifetimebound, child-scope aggregates, and self-referencing blocks. Important symbols are global `p`, `f0/f1/f2`, `g` vs `g_no_lifetime_bound`, and `copy_self_referencing_block`. Integration role is escape detection across return channels and attributes; risk is crash/regression around copied blocks with self-capture.

## `sources/llvm-project/clang/test/Analysis/stackaddrleak.cpp`
Purpose: C++ regression for returning a lambda-wrapping local capture through an inline-storage callable type. Important symbols are placement `operator new`, `myfunction::storage_t`, templated constructor, and `create_func()`. Integration role is detecting that captured stack state escapes both via the returned callable and via temporary-object wording.

## `sources/llvm-project/clang/test/Analysis/stats.c`
Purpose: smoke test for `-analyzer-stats` output under asserts builds. Important symbols are trivial `foo()` and `CHECK` lines for reachability and `RemoveDeadBindings` counters. Integration role is command-line stats surface stability.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-POSIX-lookup.c`
Purpose: ensures POSIX summary loading gracefully skips nonexistent declarations when `ModelPOSIX=true`, with no crashes and no “Loaded summary” output. Important symbols are only `bar()` and `foo()` to force summary-map initialization. Integration role is optional-summary handling robustness.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-POSIX-socket-sockaddr.cpp`
Purpose: checks POSIX socket summaries load in C++ when `sockaddr` is declared as a normal struct pointer, not a C transparent union. Important symbols are declarations for `accept`, `bind`, `getpeername`, `getsockname`, `connect`, `recvfrom`, `sendto`. Integration role is signature matching across language modes.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-POSIX.c`
Purpose: positive lookup and semantic test for a large POSIX summary set, plus argument-constraint reasoning on selected calls. Important symbols are the long `CHECK` list of loaded summaries and semantic tests for `open`, `recvfrom/sendto`, `recv/send`, `recvmsg/sendmsg`, `readlink*`, and `setsockopt`. Integration role is both summary registration breadth and a few representative postconditions/argument constraints; risk is signature drift across headers or targets.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-constraints-note-tags.cpp`
Purpose: verifies assumption note tags emitted from summary-derived argument constraints and testcase summaries. Important symbols are fake modeled functions like `__not_null`, `__single_val_0`, `__buf_size_arg_constraint_concrete`, and `__test_case_note`. Integration role is note-tag generation and interestingness propagation in text output.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-constraints-notes.cpp`
Purpose: checks wording for constraint-violation diagnostics, especially human-readable range descriptions. Important symbols are the families `__single_val_*`, `__range_*`, `__range_out_*`, and size-constraint probes. Integration role is diagnostic formatting logic for inclusive, exclusive, infinite, unioned, and complement ranges; risk is message churn if formatter rules change.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-constraints-tracking-notes.c`
Purpose: bugpath regression for buffer-size constraint reports, ensuring the path includes initialization notes that explain concrete sizes and multipliers. Important symbols are `__buf_size_arg_constraint` and `_mul`, with local buffers and scalar setup variables. Integration role is path-note tracking from symbolic size evidence into final reports.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-constraints.c`
Purpose: main semantic suite for summary-driven argument constraints, including ctype domains, not-null, buffer extents, variadics, multi-arg constraints, and POSIX fd exceptions. Important symbols are many fake checker-test hooks (`__not_null_buffer`, `__two_constrained_args`, `__arg_constrained_twice`) plus real libc APIs from `std-c-library-functions-POSIX.h`. Integration role is central end-to-end validation of summary application to state, reporting, and bugpaths; study note: several tests intentionally expect both TRUE and FALSE due to state splitting.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-constraints.cpp`
Purpose: confirms summary constraints still apply when a function uses a C++ default argument. Important symbol is `__defaultparam(void *, int y = 3)`. Integration role is signature matching and argument-index handling in C++.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-cstring-dependency.c`
Purpose: regression preventing crashes or duplicate modeling when `StdCLibraryFunctions` and `CStringChecker` overlap on `strncasecmp`. Important symbols are `strncasecmp` and checker mix `unix.StdCLibraryFunctions` plus `unix.cstring.NullArg`. Integration role is checker interaction ordering; risk is reintroducing eager pure-function evaluation before CString preconditions run.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-enabled-checkers.c`
Purpose: verifies enabled-checker listing and ordering when `unix.StdCLibraryFunctions` is present. Important output is the exact checker sequence, especially that `unix.Stream` precedes `unix.StdCLibraryFunctions` in the enabled set and weak deps appear. Integration role is analyzer registration/dependency wiring, not semantic analysis.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-arg-weakdeps.c`
Purpose: proves more specific checkers win over generic summary diagnostics for uninitialized, nonnull, and stream-null cases, while summaries still load. Important symbols are `isalnum`, `fread`, `fileno`, and the explicit first-call initialization trick via `initializeSummaryMap()`. Integration role is weak-dependency precedence between `StdCLibraryFunctions` and dedicated checkers.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-char-uchar-conv.c`
Purpose: regression for false `unix.Errno` reports when `char *` APIs are called through casts from `unsigned char *`. Important symbols are `getcwd`, `fgets`, `mkdtemp`, `fputc`, and simulated `errno`. Integration role is cast/region normalization around modeled library calls.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-eof-2-rad.c`
Purpose: checks EOF reasoning remains correct with a nonstandard negative binary-literal definition under C23. Important symbols are `#define EOF (-0b11)`, `getc`, and `clang_analyzer_eval(y == EOF)`. Integration role is sign/radix correctness in modeled return ranges.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-eof.c`
Purpose: broader EOF-range regression across multiple Linux targets with unorthodox `EOF (-2)`. Important symbols are `getc`, loop variable `x`, and post-call `y` checks proving non-EOF returns are `[0,255]` and negative implies exactly EOF. Integration role is target-independent range modeling of byte-reading APIs.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-inlined.c`
Purpose: crash-only test when a standard function name is redefined in user code and callable through a function pointer. Important symbols are local `isdigit` definition and loop on `func(x)`. Integration role is preventing summary/inlining confusion with user implementations.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-lookup.c`
Purpose: confirms summary lookup for a simple C declaration of `fread`. Important symbols are `size_t`, opaque `FILE`, and dummy `bar()` call to initialize the summary map. Integration role is baseline signature matching in C.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-lookup.cpp`
Purpose: C++ lookup regression ensuring only the matching `FILE *` overload of `fread` gets a summary, not an unrelated `MyFile *` overload. Important symbols are the two overloads. Integration role is overload-sensitive summary matching.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-path-notes.c`
Purpose: checks bugpath notes around library-summary-induced assumptions and downstream bugs. Important symbols are `getenv`, `isalpha`, `isdigit`, `islower`, `ftell`, `dup`, `fileno`, and `readlink`. Integration role is path-note placement quality: notes should appear on assumption points or value assignments, not merely on every modeled call.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-restrict.c`
Purpose: validates C signature matching respects `restrict` qualifiers for summary lookup. Important symbols are three `__test_restrict_param_*` declarations differing only in qualifiers. Integration role is declaration matching strictness in C.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-restrict.cpp`
Purpose: companion C++ test showing summary lookup is looser and does not require matching `__restrict`. Important symbols are the two declarations with and without `__restrict`. Integration role is language-mode-specific prototype matching.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions-vs-stream-checker.c`
Purpose: compares semantic results when `unix.Stream`, `unix.StdCLibraryFunctions`, or both are enabled. Important symbols are `fopen`, `fwrite`, `clang_analyzer_eval(x <= 10)` and exact loaded-summary checks. Integration role is consistency and coexistence between dedicated stream modeling and generic function summaries.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions.c`
Purpose: main non-POSIX summary suite for ctype, stdio, `read/write`, `getline/getdelim`, and `getenv` behavior across several Linux targets. Important symbols are the loaded-summary list plus many semantic assertions like `isascii`, `islower`, `getchar`, `fread/fwrite`, and `getenv` branch splitting. Integration role is core library-function modeling; study note: tests intentionally assert both path splits and purity/non-purity, e.g. `write` invalidating globals while `isascii` does not.

## `sources/llvm-project/clang/test/Analysis/std-c-library-functions.cpp`
Purpose: ensures broken or overloaded C++ prototypes are not blindly modeled as standard-library functions. Important symbol is `bool isalpha(char)` and the resulting `UNKNOWN` evaluation. Integration role is conservative matching in C++ to avoid unsound summaries.

## `sources/llvm-project/clang/test/Analysis/std-c-library-posix-crash.c`
Purpose: crash-only POSIX regression for `mmap`/`mmap64` with large integer types and modeled summaries enabled. Important symbols are `off_t`, `off64_t`, `size_t`, and `test(long len)`. Integration role is robustness of summary application to atypical but valid prototypes.

## `sources/llvm-project/clang/test/Analysis/std-string.cpp`
Purpose: semantic and note-tag tests for `cplusplus.StringChecker`, mainly the `std::string(const char*)` non-null precondition. Important symbols are several safe constructors, null/unknown pointer cases, and follow-up `free()` double-free checks that verify the constructor constrains `p` non-null when relevant. Integration role is checker-specific modeling of standard C++ library constructors with selective note emission.

## `sources/llvm-project/clang/test/Analysis/std-variant-checker.cpp`
Purpose: end-to-end suite for `alpha.core.StdVariant`, tracking active `std::variant` alternative across constructors, assignment, moves/copies, typedefs, nested variants, pointers, temporary objects, inlined vs non-inlined calls, and `std::get`. Important symbols are helper mutators like `changeVariantType`, `changeVariantPtr`, `swap`, and many `std::get<T>` mismatch warnings. Integration role is symbolic type-state modeling for variants; risks are alias/invalidation precision and avoiding confusion with unrelated `std::get` overloads such as `std::pair`.
