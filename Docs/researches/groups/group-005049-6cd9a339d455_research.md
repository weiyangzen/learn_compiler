## `sources/llvm-project/clang/test/Analysis/track-control-dependency-conditions.cpp`
- `Purpose:` Exhaustive static-analyzer regression suite for condition tracking, especially how earlier control dependencies are surfaced in later bug paths.
- `Key symbols/config:` Uses `-analyzer-checker=core`, `track-conditions=true`, optional `track-conditions-debug=true`, and `expected` / `tracking` / `debug` note streams; also has a negative test that `track-conditions-debug` is invalid unless tracking is enabled.
- `Dependencies/integration:` The file spans globals, locals, nested calls, lambdas, condition declarations, bool conversions, loops, fields, assertion-like helpers, and short-circuit expressions to exercise note production and state propagation.
- `Risks/study notes:` Several namespaces document known edge behavior and heuristics, including a visible `TODO` around global invalidation notes, suppression for assert-like conditions, and “don’t crash” coverage for nonlogical operators.

## `sources/llvm-project/clang/test/Analysis/transparent_union_bug.c`
- `Purpose:` Crash/regression test for analyzing parameters declared with `__attribute__((transparent_union))`.
- `Key symbols/config:` `Alias` is a transparent union over `Struct *` and `long`; `foo`, `foobar`, and `foobaz` access `.ptr` or `.num` and end with `clang_analyzer_warnIfReached()`.
- `Dependencies/integration:` Runs under `core,debug.ExprInspection` on `x86_64-apple-darwin10`, so this is partly ABI-sensitive call lowering coverage.
- `Risks/study notes:` The important case is call-site conversion from `Struct *` or integer literals into the transparent union without analyzer crashes or lost reachability.

## `sources/llvm-project/clang/test/Analysis/traversal-begin-end-function.c`
- `Purpose:` Verifies traversal logging for inlined recursive calls.
- `Key symbols/config:` `debug.DumpTraversal` should emit one outer `--BEGIN FUNCTION--/--END FUNCTION--` for `inline_caller` and nested pairs for recursive `inline_callee(3)`.
- `Dependencies/integration:` Exercises function-entry/function-exit bookkeeping during inlining.
- `Risks/study notes:` A mismatch here usually means traversal stack corruption or incorrect recursion/inlining accounting.

## `sources/llvm-project/clang/test/Analysis/traversal-path-unification.c`
- `Purpose:` Tests path unification after dead bindings are removed.
- `Key symbols/config:` `CHECK(i)` is compiled in two forms; after branching on `i`, both `a()` and `b()` are treated as having equivalent effects before `c()`.
- `Dependencies/integration:` Uses `debug.DumpTraversal` to ensure the analyzer merges the two paths and emits only one end-of-function node.
- `Risks/study notes:` This is specifically guarding dead-symbol cleanup plus path-merging logic, not bug diagnostics.

## `sources/llvm-project/clang/test/Analysis/trivial-copy-struct.cpp`
- `Purpose:` Exercises analyzer handling of trivial copies, lazy compound values, and copied subobject identity.
- `Key symbols/config:` `Node`, `List`, and `Wrapper`; `copy_on_stack`, `copy_on_heap`, `deadCode`, `ptr1`, `ptr2`, and `nestedLazyCompoundVal` use `clang_analyzer_dump/value/warnIfReached`.
- `Dependencies/integration:` Runs under `core,debug.ExprInspection` and checks that copied pointers remain symbolically equal across stack copies, heap copies, assignment, and nested aggregates.
- `Risks/study notes:` The file also guards against premature symbol garbage collection, which previously dropped constraints after copying.

## `sources/llvm-project/clang/test/Analysis/unary-sym-expr-no-crash.c`
- `Purpose:` No-crash regression for unary symbolic expressions after integer casts.
- `Key symbols/config:` Runs twice with `support-symbolic-integer-casts=false/true`, `eagerly-assume=false`; `crash()` narrows `long c` into `int b` and branches on `-b`.
- `Dependencies/integration:` Pure stability coverage for `core,debug.ExprInspection`.
- `Risks/study notes:` Expected outcome is no diagnostics in either configuration; the only contract is “don’t crash”.

## `sources/llvm-project/clang/test/Analysis/unary-sym-expr.c`
- `Purpose:` Validates symbolic modeling for unary minus and bitwise not.
- `Key symbols/config:` `clang_analyzer_dump` checks printed forms for `-x`, `~x`, `-(x+y)`, and `-x+y`; `clang_analyzer_eval` checks inferred truth values under constraints.
- `Dependencies/integration:` Also covers simplification through commutative binary ops in `test_svalbuilder_simplification_*`.
- `Risks/study notes:` `test_fp` is a false-positive guard showing that `-flag == 0` should preserve enough reasoning to avoid bogus uninitialized warnings.

## `sources/llvm-project/clang/test/Analysis/unconditional-va_arg.c`
- `Purpose:` Tests `optin.core.UnconditionalVAArg`, which warns when `va_arg()` is always reached from the start of a variadic function.
- `Key symbols/config:` Covers direct use, multiple `va_arg` calls, conditional returns, constant conditions, caller-side state splits, noreturn helpers, unknown calls, wrapped helpers, and mixed `va_list` ownership cases.
- `Dependencies/integration:` Uses `system-header-simulator-for-valist.h` and text output on both Hexagon and x86_64.
- `Risks/study notes:` The file documents checker limits: it only follows one path, reports only the first unconditional `va_arg`, and may miss or overapproximate behavior around helper calls.

## `sources/llvm-project/clang/test/Analysis/undef-buffers.c`
- `Purpose:` Checks uninitialized reads from stack and heap buffers.
- `Key symbols/config:` `stackBased*` and `heapBased*` partially initialize 2-byte buffers, then read the untouched slot.
- `Dependencies/integration:` Uses `core`, `unix`, `core.uninitialized`, and optimistic dynamic memory modeling.
- `Risks/study notes:` `stackBased3` also exercises conditional-path note generation for the undefined read.

## `sources/llvm-project/clang/test/Analysis/undef-call.c`
- `Purpose:` CTU crash regression for indirect calls with no recoverable runtime definition.
- `Key symbols/config:` Enables `experimental-enable-naive-ctu-analysis=true`; `main()` calls uninitialized function pointer `s.fp()` from a local struct.
- `Dependencies/integration:` The important interaction is between indirect-call modeling and CTU lookup.
- `Risks/study notes:` Expected result is only stability: no diagnostics, no crash in `AnyFunctionCall::getRuntimeDefinition`.

## `sources/llvm-project/clang/test/Analysis/undefined-new-element.cpp`
- `Purpose:` Tests `core.uninitialized.NewArraySize` on uninitialized `new[]` element counts.
- `Key symbols/config:` Covers direct locals, references, function returns, multidimensional arrays, and placement `new[]`.
- `Dependencies/integration:` Uses `system-header-simulator-cxx.h`; diagnostics are text-path notes around `n`, `ref`, and `foo()`.
- `Risks/study notes:` Placement `new[]` shows the checker should diagnose count evaluation independently of allocator/storage source.

## `sources/llvm-project/clang/test/Analysis/unified-sources/UnifiedSource-1.cpp`
- `Purpose:` Aggregates multiple `.cpp` sources into one translation unit while preserving their diagnostics.
- `Key symbols/config:` Includes `source1.cpp` and `source2.cpp`; run line expects `core` warnings to still be reported from included files.
- `Dependencies/integration:` This is specifically about unified-source build behavior.
- `Risks/study notes:` It also indirectly exercises whether per-file heuristics still work when code is pulled in via `#include`.

## `sources/llvm-project/clang/test/Analysis/unified-sources/container.h`
- `Purpose:` Minimal header-only container type used to test analyzer inlining heuristics.
- `Key symbols/config:` `ContainerInHeaderFile` defines nested `Iterator`, `begin/end`, and inline `method()` returning `0`.
- `Dependencies/integration:` Included by `source1.cpp`.
- `Risks/study notes:` The header location matters: later tests rely on header-defined methods being treated differently from code-file-defined methods.

## `sources/llvm-project/clang/test/Analysis/unified-sources/source1.cpp`
- `Purpose:` Provides a warning-bearing source file for unified-source inclusion tests.
- `Key symbols/config:` `foo(int x)` divides by `x`; `testContainerMethodInHeaderFile()` calls `Cont.method()` and expects no warning.
- `Dependencies/integration:` Includes `container.h`, so it couples unified-source diagnostics with header inlining heuristics.
- `Risks/study notes:` The contrast is intentional: included source warnings should survive, but header container methods may be trusted enough to suppress a divide-by-zero report.

## `sources/llvm-project/clang/test/Analysis/unified-sources/source2.cpp`
- `Purpose:` Second included source for unified-source diagnostics.
- `Key symbols/config:` `testNullDereference()` dereferences `x = 0`; `ContainerInCodeFile::method()` returns `0`, and `testContainerMethodInCodeFile()` should warn.
- `Dependencies/integration:` Contrasts with `source1.cpp` by defining the container class in the code file itself.
- `Risks/study notes:` This isolates the effect of source location on container-method inlining heuristics.

## `sources/llvm-project/clang/test/Analysis/uninit-bug-first-iteration-init.c`
- `Purpose:` Regression for a loop-carried variable that is definitely initialized on the first iteration.
- `Key symbols/config:` In `bar()`, `inc` is assigned when `i % size == 0`; with `i` starting at `0`, `result += inc * inc` should be safe.
- `Dependencies/integration:` Depends on the analyzer understanding first-iteration control flow through the `for` loop.
- `Risks/study notes:` This is a narrow false-positive guard around loop initialization reasoning.

## `sources/llvm-project/clang/test/Analysis/uninit-const.c`
- `Purpose:` Large C suite for uninitialized-data diagnostics when passed to const-qualified APIs.
- `Key symbols/config:` Uses `core.CallAndMessage:ArgPointeeInitializedness=true`; covers const pointers, arrays, static arrays, variadics, pointer propagation through assignments and returns, and heap allocations.
- `Dependencies/integration:` Includes `system-header-simulator.h` and mixes `core`, `unix.Malloc`, and `debug.ExprInspection`.
- `Risks/study notes:` The main study axis is distinguishing “uninitialized pointee” from “uninitialized scalar argument”, especially across alias chains and variadic calls.

## `sources/llvm-project/clang/test/Analysis/uninit-const.cpp`
- `Purpose:` C++ version of const-argument initializedness checks.
- `Key symbols/config:` Tests const references, reference chains, `new int`, pointer-to-uninitialized memory, and by-reference propagation via `f6_1_sub`.
- `Dependencies/integration:` Uses `system-header-simulator-cxx.h` and `cplusplus.NewDelete`.
- `Risks/study notes:` The comments call out a misleading note for `new int`; otherwise the file is mostly about correct propagation through C++ reference semantics.

## `sources/llvm-project/clang/test/Analysis/uninit-exhaustive-switch-bug.c`
- `Purpose:` Regression that an exhaustive `switch` initializes a variable on all reachable paths.
- `Key symbols/config:` `switch (test & 0x1)` covers `case 0` and `case 1`, assigns `value = 0`, then uses `offset += value`.
- `Dependencies/integration:` Pure `core` no-diagnostic test.
- `Risks/study notes:` Guards analyzer completeness reasoning for small integral partitions.

## `sources/llvm-project/clang/test/Analysis/uninit-structured-binding-array.cpp`
- `Purpose:` Tests C++17 structured bindings over arrays with partially initialized elements.
- `Key symbols/config:` Covers by-value, lvalue-ref, and rvalue-ref bindings; initialized/uninitialized arrays; mutation after binding; syntax variants; large arrays; non-POD arrays; and user-defined constructors.
- `Dependencies/integration:` Uses `core,debug.ExprInspection` and many `clang_analyzer_eval` assertions.
- `Risks/study notes:` Several `FIXME` comments show current limitations around reading undefined values from lazy compound values and around larger array handling.

## `sources/llvm-project/clang/test/Analysis/uninit-structured-binding-struct.cpp`
- `Purpose:` Structured-binding initializedness coverage for plain aggregates.
- `Key symbols/config:` Structs `s`, `s2`, and `s3`; tests by-value, by-ref, and by-rvalue-ref decomposition plus nested aggregates with default member initializers.
- `Dependencies/integration:` Uses `clang_analyzer_eval` to confirm field aliasing and value propagation.
- `Risks/study notes:` The nested `s3` cases explicitly mark current `UNKNOWN` behavior for undefined reads from lazy compound values.

## `sources/llvm-project/clang/test/Analysis/uninit-structured-binding-tuple.cpp`
- `Purpose:` Exercises tuple-like structured bindings, including custom `tuple_size`, `tuple_element`, and `get`.
- `Key symbols/config:` Defines `std::mock_pair`, macro-generated tuple-like structs, mixed reference/value element types, user-defined `get` overloads, uninitialized tuple-like objects, and syntax variants `=`, `{}`, and `()`.
- `Dependencies/integration:` Heavy use of `clang_analyzer_eval`; depends on the analyzer’s tuple-like decomposition model rather than aggregate decomposition only.
- `Risks/study notes:` Important edge cases are `get` with side effects, reference elements that should alias originals, and uninitialized values flowing through tuple-like calls.

## `sources/llvm-project/clang/test/Analysis/uninit-val-const-likeness.c`
- `Purpose:` Regression for “const-likeness” through pointer qualifiers and typedefs.
- `Key symbols/config:` `Params`, `create*`, and `work*` copy a zero-initialized temp array into an output array using differently qualified parameter types.
- `Dependencies/integration:` Pure `core` no-diagnostic coverage.
- `Risks/study notes:` This guards against false positives when the analyzer sees writes through `const`-qualified pointer layers or typedef-expanded forms.

## `sources/llvm-project/clang/test/Analysis/uninit-vals-union.c`
- `Purpose:` No-crash coverage for union memory treated through an incompatible pointer cast.
- `Key symbols/config:` `U` is a union with `int y`; it is cast to `A *` and dereferenced after a compile-time incompatible-pointer-types warning.
- `Dependencies/integration:` Runs under `core.builtin`.
- `Risks/study notes:` The analyzer should tolerate the bad cast and not crash even though C typing is already invalid.

## `sources/llvm-project/clang/test/Analysis/uninit-vals.c`
- `Purpose:` Broad C regression suite for uninitialized-value diagnostics.
- `Key symbols/config:` Covers uninitialized arguments, arithmetic, dereferences, partial struct initialization, invalidation through calls, nonnull-attribute regressions, union/struct initializers with side effects, bad function-pointer casts, blocks, and partially initialized return structs.
- `Dependencies/integration:` Uses `core` with text output and blocks enabled.
- `Risks/study notes:` Key study points are aggregate invalidation (`rdar_6451816`), side-effectful initializers (`pr4631`), and preserving uninitialized-subfield diagnostics across returns (`getHalfPoint`).

## `sources/llvm-project/clang/test/Analysis/uninit-vals.cpp`
- `Purpose:` C++ regression coverage for trivial copies involving undefined subobjects.
- `Key symbols/config:` `PerformTrivialCopyForUndefs::foo()` copies `c2->b.a` into `c1.b.a`; `gh_178797` exercises assignment of `UndefinedVal` inside a swap-like helper.
- `Dependencies/integration:` Built once with only `core.builtin` for no-crash and once with `core` for an expected uninitialized warning.
- `Risks/study notes:` The main contract is that trivial-copy code paths must survive undefined data even when undef-checking is disabled.

## `sources/llvm-project/clang/test/Analysis/uninitialized-branch.c`
- `Purpose:` Focused branch-condition diagnostics for uninitialized values.
- `Key symbols/config:` Tests `if`, `&&`, ternary `?:`, `while`, `do/while`, and `switch`.
- `Dependencies/integration:` Pure `core` coverage with `-Wno-uninitialized` to isolate analyzer warnings.
- `Risks/study notes:` Useful for checking which AST node gets blamed when the branch condition is compound.

## `sources/llvm-project/clang/test/Analysis/unions.cpp`
- `Purpose:` C++ union-modeling regression suite.
- `Key symbols/config:` `PR14054_*` cover implicit union assignment and active-member tracking; `PR17596` covers leaks, copies, and invalidation of union-held pointers; later namespaces test assumptions on union contents and deleted union destructors.
- `Dependencies/integration:` Uses `core,unix.Malloc,debug.ExprInspection` with `eagerly-assume=false`.
- `Risks/study notes:` The file is primarily about avoiding type/offset confusion when unions are copied and when their active member changes.

## `sources/llvm-project/clang/test/Analysis/unix-api.c`
- `Purpose:` Validates `unix.API` checks for `open()` and `openat()`.
- `Key symbols/config:` Warns on excessive argument counts and non-integer mode arguments; accepts correct integer-mode cases.
- `Dependencies/integration:` Pure C API-shape checking over declared libc signatures.
- `Risks/study notes:` This file is about call-shape recognition, not resource modeling.

## `sources/llvm-project/clang/test/Analysis/unix-api.cpp`
- `Purpose:` C++ name-lookup version of the Unix API checks.
- `Key symbols/config:` Global `::open` should be treated as POSIX `open`, while `MyNameSpace::open` and `MyClass::open` must not trigger UnixAPI warnings.
- `Dependencies/integration:` Exercises namespace qualification, `using namespace`, and class-member resolution.
- `Risks/study notes:` Guards against false positives from any function merely named `open`.

## `sources/llvm-project/clang/test/Analysis/unix-fns-o_creat.c`
- `Purpose:` Checks that `open()` requires a mode argument whenever `O_CREAT` may be set.
- `Key symbols/config:` Uses explicit macro values for `O_RDONLY`, `O_WRONLY`, and `O_CREAT`; path-sensitive case `missing_mode_2()` builds flags conditionally.
- `Dependencies/integration:` Uses `core,unix.API` with text output.
- `Risks/study notes:` This is a path-sensitive flag-propagation test, not just literal-constant matching.

## `sources/llvm-project/clang/test/Analysis/unix-fns.c`
- `Purpose:` Large Unix/API/OS X portability suite with plist/html output checks.
- `Key symbols/config:` Covers `open/openat`, `dispatch_once`, `pthread_once`, zero-sized `malloc/calloc/realloc/alloca/valloc`, and block inlining through `dispatch_sync` and `dispatch_once`.
- `Dependencies/integration:` Uses `core,unix.API,osx.API,optin.portability` with `faux-bodies=true`, blocks enabled, and normalized plist comparisons.
- `Risks/study notes:` Important analyzer roles here are API misuse detection, path notes for inlined blocks, and ensuring portability checkers coexist without suppressing core findings.

## `sources/llvm-project/clang/test/Analysis/unreachable-code-exceptions.cpp`
- `Purpose:` Ensures the unreachable-code checker respects exception constructs.
- `Key symbols/config:` `try`/`catch` in `fp_90162()` should produce no diagnostics.
- `Dependencies/integration:` Requires `-fcxx-exceptions -fexceptions` and `alpha.deadcode.UnreachableCode`.
- `Risks/study notes:` The key rule is that catch handlers are assumed reachable.

## `sources/llvm-project/clang/test/Analysis/unreachable-code-path.c`
- `Purpose:` Mixed CFG-level and path-sensitive unreachable-code regression suite.
- `Key symbols/config:` Covers unreachable switch statements, dead labels, infinite loops, null checks after guaranteed dereference, false-positive suppressions for constants/macros, inlined calls, switch defaults, and declaration corner cases.
- `Dependencies/integration:` Uses `core`, `deadcode.DeadStores`, and `alpha.deadcode.UnreachableCode`.
- `Risks/study notes:` Multiple tests guard against duplicate reporting and against divergence between the CFG and the ExplodedGraph.

## `sources/llvm-project/clang/test/Analysis/unsupported-types.c`
- `Purpose:` Verifies that unsupported scalar types remain `UNKNOWN` rather than being mis-modeled.
- `Key symbols/config:` `_Complex` integer/float cases and `long double` cases all use `clang_analyzer_eval`.
- `Dependencies/integration:` Runs on multiple triples to cover target-dependent type support differences.
- `Risks/study notes:` This file is about graceful degradation of symbolic reasoning.

## `sources/llvm-project/clang/test/Analysis/use-after-move-invalidation.cpp`
- `Purpose:` Regression suite for move-state invalidation after opaque calls.
- `Key symbols/config:` `Foo::testOpaqueMemberFun()` shows opaque member calls clear region state; `testOpaqueFreeFun()` shows opaque free functions do not; standalone tests cover repeated moves of ordinary objects and pass-by-ref invalidation.
- `Dependencies/integration:` Uses `cplusplus.Move` and `std::unique_ptr` from the simulator header.
- `Risks/study notes:` The contrast between smart-pointer nullness and generic moved-from state is deliberate and important.

## `sources/llvm-project/clang/test/Analysis/use-after-move.cpp`
- `Purpose:` Main behavioral suite for the `cplusplus.Move` checker.
- `Key symbols/config:` Multiple run lines vary `WarnOn`, exploration strategy, and checker combinations; `A`, `B`, `C`, STL fields, `std::unique_ptr`, templates, loops, branches, sequencing, subregions, and interprocedural calls are all exercised.
- `Dependencies/integration:` Also uses `core`, `cplusplus.SmartPtrModeling`, and `debug.ExprInspection`; one run checks emitted `checker_messages`.
- `Risks/study notes:` This file documents most checker heuristics: reinitialization, move-safe methods, reset-like methods, local/global/member handling, path exclusivity, sequencing rules, and when smart pointers should produce null-deref reports instead of generic move warnings.

## `sources/llvm-project/clang/test/Analysis/valist-as-lazycompound.c`
- `Purpose:` No-diagnostic test for passing `va_list` as a lazy compound value into `vsprintf`.
- `Key symbols/config:` `_dprintf()` uses `__builtin_va_start`, `vsprintf`, and `__builtin_va_end`.
- `Dependencies/integration:` Runs on an ARM-like triple with `security.VAList`.
- `Risks/study notes:` This is ABI-sensitive because some targets represent `va_list` as aggregate storage rather than a simple scalar.

## `sources/llvm-project/clang/test/Analysis/valist-uninitialized-no-undef.c`
- `Purpose:` Ensures VAList-specific diagnostics appear without generic uninitialized-noise.
- `Key symbols/config:` Covers direct `va_arg` on uninitialized lists, inlined helper calls, uninitialized `vprintf`, and released `vsprintf`.
- `Dependencies/integration:` Uses `system-header-simulator-for-valist.h` with `core,security.VAList`.
- `Risks/study notes:` The file is valuable for note attribution across inlining and for distinguishing “uninitialized” from “already released”.

## `sources/llvm-project/clang/test/Analysis/valist-uninitialized.c`
- `Purpose:` Core lifecycle state-machine coverage for `va_list`.
- `Key symbols/config:` Tests uninitialized use, use-after-`va_end`, conditional initialization, pointer aliases, reinitialization, `va_copy`, helper calls, and C23 single-argument `va_start`.
- `Dependencies/integration:` Swaps between C23 and pre-C23 simulator headers based on `__STDC_VERSION__`.
- `Risks/study notes:` Good study file for the checker’s state transitions: initialized, ended, copied unknown, copied uninitialized, and copied released.

## `sources/llvm-project/clang/test/Analysis/valist-unterminated.c`
- `Purpose:` Companion checker coverage for leaked or overwritten initialized `va_list` objects.
- `Key symbols/config:` Tests returning with live `va_list`, reinitializing without ending, self-copy, overwrite from uninitialized/unknown/released sources, arrays, structs, and casts.
- `Dependencies/integration:` Uses the same C23/pre-C23 header split as `valist-uninitialized.c`.
- `Risks/study notes:` Several cases are explicitly documenting imperfect behavior, especially around aliasing through pointers.

## `sources/llvm-project/clang/test/Analysis/vfork.c`
- `Purpose:` Tests both insecure-API and post-`vfork` child-process restrictions.
- `Key symbols/config:` Successful child paths may call exec-family functions and `_exit`; assignments, arbitrary calls, and `return` after `vfork()` should warn.
- `Dependencies/integration:` Uses `security.insecureAPI.vfork` and `unix.Vfork` in both C and C++ modes.
- `Risks/study notes:` Parent-path non-restriction and “unbound pid” cases are explicitly covered, so this file is both semantic and path-splitting regression coverage.

## `sources/llvm-project/clang/test/Analysis/virtualcall-fixits.cpp`
- `Purpose:` Verifies fix-it hints for virtual-call-during-construction diagnostics.
- `Key symbols/config:` `S::S()` calls `foo()`; expected fix-it inserts `S::` to make the non-virtual dispatch explicit.
- `Dependencies/integration:` Uses `optin.cplusplus.VirtualCall:ShowFixIts=true` and checks both text output and plist fixit payloads.
- `Risks/study notes:` This is about diagnostic UX stability as much as semantic correctness.

## `sources/llvm-project/clang/test/Analysis/virtualcall-plist.cpp`
- `Purpose:` Validates plist payload differences between pure and impure virtual-call checkers.
- `Key symbols/config:` `S::S()` calls both virtual `foo()` and pure virtual `bar()`, and FileCheck matches checker names/messages in plist output.
- `Dependencies/integration:` Runs with `cplusplus.PureVirtualCall`, `optin.cplusplus.VirtualCall`, and both together.
- `Risks/study notes:` The file guards the diagnostic classification boundary between UB on pure virtual calls and dispatch-bypass warnings on ordinary virtual calls.

## `sources/llvm-project/clang/test/Analysis/virtualcall.cpp`
- `Purpose:` Broad semantic suite for virtual calls during construction and destruction.
- `Key symbols/config:` Classes `A` through `Y`, plus `header::Z`, cover pure/impure calls, qualified calls, `final`, indirect member-pointer invocation, helper-mediated calls, recursion, references to `*this`, and system-header suppression.
- `Dependencies/integration:` Uses `optin.cplusplus.VirtualCall`, `cplusplus.PureVirtualCall`, and `debug.ExprInspection`, plus included headers.
- `Risks/study notes:` The file is the best visible map of the checker’s heuristics for when virtual dispatch is considered bypassed versus explicitly safe.

## `sources/llvm-project/clang/test/Analysis/virtualcall.h`
- `Purpose:` Header-side constructor virtual call used by the main virtual-call suite.
- `Key symbols/config:` `header::Z::Z()` calls `foo()` and expects an impure warning.
- `Dependencies/integration:` Included by `virtualcall.cpp`.
- `Risks/study notes:` Confirms diagnostics still work when the problematic call originates from a header.

## `sources/llvm-project/clang/test/Analysis/vla-overflow.c`
- `Purpose:` Detects oversized VLA declarations caused by multiplication overflow.
- `Key symbols/config:` `BIGINDEX` is chosen so `char[x][x][x][x]` overflows first on 64-bit `size_t`; tested in both `sizeof` and `typedef` contexts.
- `Dependencies/integration:` Uses `core` on `x86_64-pc-linux-gnu`.
- `Risks/study notes:` The final case demonstrates a near-boundary configuration that should not warn.

## `sources/llvm-project/clang/test/Analysis/vla.c`
- `Purpose:` General VLA checker coverage.
- `Key symbols/config:` Zero-sized, uninitialized-sized, negative-sized, signedness-sensitive, multidimensional, `typedef`, `sizeof`, and symbolic-extent cases are all present.
- `Dependencies/integration:` Uses `clang_analyzer_getExtent` and `clang_analyzer_eval` to verify extent modeling.
- `Risks/study notes:` The closing `b()` regression shows the analyzer should survive more complex symbolic size expressions even if it cannot fully reason about them.

## `sources/llvm-project/clang/test/Analysis/void-call-exit-modelling.c`
- `Purpose:` Leak-path-note regression for loops that break out of an otherwise infinite construct.
- `Key symbols/config:` `inf_loop_break_callee`, `inf_loop_break_caller`, and `inf_loop_break_top` allocate memory, enter `while (1)`, then `break`.
- `Dependencies/integration:` Uses `core,unix.Malloc` with text output to check path notes around loop exits.
- `Risks/study notes:` The study point is exit modeling and note sequencing, not allocation correctness.

## `sources/llvm-project/clang/test/Analysis/weak-dependencies.c`
- `Purpose:` Ensures weak checker dependencies do not suppress core diagnostics.
- `Key symbols/config:` `fread` is declared `nonnull(1)`; calling it with `p = 0` should still yield `core.NonNullParamChecker`.
- `Dependencies/integration:` Runs `unix.StdCLibraryFunctions` alongside `core`.
- `Risks/study notes:` This is a small but important interoperability test.

## `sources/llvm-project/clang/test/Analysis/weak-functions.c`
- `Purpose:` Exercises weak-import function semantics across multiple checkers.
- `Key symbols/config:` Covers equality tests on weak functions, indirect calls, freeing function addresses, string APIs on function addresses, `dispatch_once`, and weak CF ownership APIs.
- `Dependencies/integration:` Uses `core`, alpha/core, debug inspection, Unix/string/API, OS X retain-count, blocks, and weak-import declarations.
- `Risks/study notes:` The main risk area is treating weak imports as maybe-null while still allowing downstream checkers to reason about them.

## `sources/llvm-project/clang/test/Analysis/wstring.c`
- `Purpose:` Large wide-character libc modeling suite.
- `Key symbols/config:` Tests `wmemcpy`, `wmempcpy`, `wmemmove`, `wmemcmp`, `wcslen`, and `wcsnlen` under builtin and non-builtin names, with bounds, overlap, null, return-value, and symbolic-length checks.
- `Dependencies/integration:` Uses `core`, `unix.cstring`, `alpha.unix.cstring`, and `debug.ExprInspection`; includes invalidation cases for globals, subregions, and pointer indirection.
- `Risks/study notes:` This file is high value for string-length caching and invalidation behavior, plus graceful handling of unsupported float-to-size conversions.

## `sources/llvm-project/clang/test/Analysis/yaccignore.c`
- `Purpose:` Verifies default suppression of diagnostics in Bison-generated files.
- `Key symbols/config:` The “A Bison parser” banner marks the file as generated; `foo()` only reports reachability when `ignore-bison-generated-files=false`.
- `Dependencies/integration:` Uses `core,debug.ExprInspection`.
- `Risks/study notes:` Good for understanding analyzer file-origin filtering behavior.

## `sources/llvm-project/clang/test/Analysis/z3/D83660.c`
- `Purpose:` No-crash z3-constraint-manager regression with mocked solver responses ending in `UNDEF`.
- `Key symbols/config:` `D83660(int b)` only branches on `b` and then evaluates `(void)b`.
- `Dependencies/integration:` Requires z3 plus the preload mock plugin and `-analyzer-constraints=z3`.
- `Risks/study notes:` This is purely solver-integration stability coverage.

## `sources/llvm-project/clang/test/Analysis/z3/Inputs/MockZ3_solver_check.cpp`
- `Purpose:` Provides a deterministic LD_PRELOAD override for `Z3_solver_check`.
- `Key symbols/config:` Reads `Z3_SOLVER_RESULTS`, tokenizes `SAT/UNSAT/UNDEF`, advances a cursor, prints the chosen result, and aborts if the sequence is missing or not fully consumed.
- `Dependencies/integration:` Uses `z3.h`, `dlfcn.h`, process constructor/destructor hooks, and standard C library routines.
- `Risks/study notes:` This file is infrastructure for z3 crosscheck tests; cursor-consumption checks make test expectations strict.

## `sources/llvm-project/clang/test/Analysis/z3/PR37855.c`
- `Purpose:` z3 crosscheck crash/regression around odd pointer/integer comparisons and maybe-uninitialized state.
- `Key symbols/config:` `k()` builds a tiny path structure, compares casted pointers/ints via `q()`, and later branches on possibly uninitialized `nodep`.
- `Dependencies/integration:` Runs once without and once with `crosscheck-with-z3=true`.
- `Risks/study notes:` The meaningful outcome is that the branch warning survives and z3 crosschecking does not crash.

## `sources/llvm-project/clang/test/Analysis/z3/apsint.c`
- `Purpose:` No-diagnostic z3 regressions for APSInt-related cases.
- `Key symbols/config:` One case uses a GNU statement expression inside `_Bool a(void)`; the other uses `_Bool a = b | 0` inside an infinite loop.
- `Dependencies/integration:` Pure `core` on x86_64.
- `Risks/study notes:` Intended only to keep these AST/value forms from crashing the analyzer.

## `sources/llvm-project/clang/test/Analysis/z3/bitint-z3.c`
- `Purpose:` Regression for `_BitInt` support in z3 crosscheck conversion.
- `Key symbols/config:` Functions use `_BitInt(35)` and `_BitInt(3)` in conditions and GNU `?:` expressions, then force a reachable warning.
- `Dependencies/integration:` Requires z3 and `crosscheck-with-z3=true`.
- `Risks/study notes:` The key risk is mismatched SMT bitwidth handling.

## `sources/llvm-project/clang/test/Analysis/z3/crosscheck-statistics.c`
- `Purpose:` Verifies z3 crosscheck statistics counters.
- `Key symbols/config:` `accepting()` yields a real divide-by-zero report; `rejecting()` constructs an infeasible path that should be refuted.
- `Dependencies/integration:` Uses `-analyzer-stats` and `FileCheck` against `BugReporter` and `Z3CrosscheckOracle` counts.
- `Risks/study notes:` This is instrumentation validation, not semantic-path modeling.

## `sources/llvm-project/clang/test/Analysis/z3/cstring-addrspace.c`
- `Purpose:` z3 refutation regression for different pointer widths across address spaces.
- `Key symbols/config:` AMDGPU-specific `DEVICE` pointers live in address space 3 with 32-bit pointer size, while generic pointers are 64-bit; specialized `memcpy` calls then force reachable reports.
- `Dependencies/integration:` Uses `alpha.unix.cstring`, debug inspection, and `crosscheck-with-z3=true`.
- `Risks/study notes:` The bug class is SMT serialization of mixed-width pointers during refutation, not the cstring diagnosis itself.

## `sources/llvm-project/clang/test/Analysis/z3/pretty-dump.c`
- `Purpose:` Checks pretty-printed z3 constraints in analyzer state dumps.
- `Key symbols/config:` Inside `if (x == 3)`, `clang_analyzer_printState()` should show a range encoding equivalent to `x == 3`.
- `Dependencies/integration:` Requires the z3 constraint manager.
- `Risks/study notes:` Useful as a reference for current z3-state dump formatting.

## `sources/llvm-project/clang/test/Analysis/z3/unary-sym-expr-z3-refutation.c`
- `Purpose:` No-crash regression for z3 refutation involving unary symbolic expressions after casts.
- `Key symbols/config:` Multiple runs vary symbolic-cast support and z3 crosscheck; `k()` computes `j += -h < 0` where `j` is uninitialized.
- `Dependencies/integration:` Requires z3 for the crosscheck runs.
- `Risks/study notes:` The warning itself is from uninitialized assignment; the real target is stability of unary-minus serialization.

## `sources/llvm-project/clang/test/Analysis/z3/z3-crosscheck-max-attempts.cpp`
- `Purpose:` Tests configuration and retry behavior for z3 crosscheck query attempts.
- `Key symbols/config:` Checks default `crosscheck-with-z3-max-attempts-per-query = 3`, rejects `0`, and uses the preload mock to script `UNDEF/UNSAT/SAT` sequences against `div_by_zero_test()`.
- `Dependencies/integration:` Requires z3, the mock plugin, and asserts.
- `Risks/study notes:` This file defines the policy boundary: `UNSAT` or exhausted `UNDEF` refutes, while any `SAT` within the attempt limit accepts.

## `sources/llvm-project/clang/test/Analysis/z3/z3-crosscheck.c`
- `Purpose:` Compares baseline reports with z3-refuted reports and guards several z3 crash paths.
- `Key symbols/config:` `foo()` and `unary()` use contradictory bitwise conditions that should be refuted only with z3 crosscheck; later functions cover pointer-difference reasoning, float unary ops, and unrelated uninitialized diagnostics.
- `Dependencies/integration:` Uses `core,unix.Malloc,debug.ExprInspection` on x86_64.
- `Risks/study notes:` Strong study file for understanding which reports z3 is expected to eliminate versus which unrelated warnings must remain.

## `sources/llvm-project/clang/test/Analysis/z3/z3-refute-enum-crash.cpp`
- `Purpose:` Regression for z3 refutation over enums whose symbolic width differs from promoted arithmetic width.
- `Key symbols/config:` Scoped and unscoped enums with `unsigned char` backing are cast/anded into `int` expressions, then dumped under a constrained branch.
- `Dependencies/integration:` Runs with and without `crosscheck-with-z3` and with/without symbolic integer casts.
- `Risks/study notes:` The visible expected dumps show the distinction between explicit symbolic casts and legacy missing-cast behavior.

## `sources/llvm-project/clang/test/Analysis/z3/z3-unarysymexpr.c`
- `Purpose:` Direct z3/unary-symbolic-expression crash regression.
- `Key symbols/config:` Covers `~(x && y)`, `-b == a` where `b` is boolean-like, float unary cases, and pointer deref reports triggered under unary conditions.
- `Dependencies/integration:` Runs under the z3 constraint manager and under crosscheck mode.
- `Risks/study notes:` Comments document the historical root cause: boolean expressions serialized as booleans, then illegally negated, which required boolean-to-bitvector conversion.

## `sources/llvm-project/clang/test/Analysis/zero-operands.c`
- `Purpose:` Checks simplification when arithmetic uses a boolean-like `0` or `1` operand.
- `Key symbols/config:` After `a = x < 0`, `clang_analyzer_dump` verifies `a * y`, `y * a`, `a % y`, and `a / y` collapse to either constants or compact symbolic forms.
- `Dependencies/integration:` Uses eager bifurcation and `debug.ExprInspection`.
- `Risks/study notes:` Good micro-tests for SValBuilder algebraic simplification.

## `sources/llvm-project/clang/test/Analysis/zero-size-non-pod-array.cpp`
- `Purpose:` Tests analyzer treatment of zero-sized arrays with non-trivial element types.
- `Key symbols/config:` `S` counts constructor/destructor calls; cases cover stack/heap arrays, multidimensional arrays, lambdas, captures, structured bindings, and zero-sized array members.
- `Dependencies/integration:` Runs in both C++11 and C++17; some cases are gated by language mode.
- `Risks/study notes:` The file explicitly documents current limitations around lambda-capture temporaries and capture of unrelated uninitialized scalars.

## `sources/llvm-project/clang/test/C/C11/n1282.c`
- `Purpose:` Front-end `-Wunsequenced` conformance test for WG14 N1282.
- `Key symbols/config:` Global `g`, helper `f(int)`, and three expressions in `main()` distinguish unsequenced modifications from sequenced function calls.
- `Dependencies/integration:` Uses `clang_cc1`, not the static analyzer.
- `Risks/study notes:` Only the direct multiple writes to `g` should warn; function calls serve as the sequenced contrast case.

## `sources/llvm-project/clang/test/C/C11/n1285.c`
- `Purpose:` Front-end lifetime-warning suite for temporary objects containing arrays, following WG14 N1285.
- `Key symbols/config:` `struct X`, `union U`, `f()`, `g()`, and pointer extractions from temporaries through returns, ternaries, comma, casts, and assignments.
- `Dependencies/integration:` Runs in C99, C11, and C++11 modes with separate expected warning sets.
- `Risks/study notes:` The important distinction is between safely using the temporary within the full expression and incorrectly storing a pointer that outlives that temporary.
