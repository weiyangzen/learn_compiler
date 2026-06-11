## `sources/llvm-project/clang/test/Analysis/clang-suppress/friends.cpp`
Regression matrix for `[[clang::suppress]]` on friend functions, friend templates, explicit specializations, friend classes, and edge cases. Key symbols are the `A1`-`E8` cases plus `TypeA/TypeB/Specialized`; the test depends on `core,debug.ExprInspection` and verifies that suppression follows the lexical owner of inline friend bodies but not out-of-line definitions or external explicit specializations. Study note: ADL and instantiation visibility are part of the contract, especially `E6` where class-template instantiation is required before the friend becomes callable.

## `sources/llvm-project/clang/test/Analysis/clang-suppress/function-templates.cpp`
Covers suppression rules for function templates and explicit specializations. Important cases are attribute-on-forward-decl, attribute-on-primary, attribute-on-specialization, and variadics; it checks that only the declaration actually analyzed owns suppression, so forward-decl-only attributes do not affect later out-of-line bodies. Risk area is template specialization dispatch: primary and explicit specialization must remain independently suppressible.

## `sources/llvm-project/clang/test/Analysis/clang-suppress/lambdas.cpp`
Exercises how `[[clang::suppress]]` propagates into lambda bodies across blocks, methods, templates, namespaces, captures, IILEs, nested lambdas, and generic lambdas. Symbols `B_SuppressedClass`, `SuppressedNS`, `tmpl_func_with_lambda`, `H_SuppressedTmpl`, and the selective variable-level attribute show the integration points; the dependency is the analyzer’s handling of synthesized lambda call operators. Study note: this file checks both reachability diagnostics and memory errors, so suppression must cover the generated closure method body, not just the enclosing syntax.

## `sources/llvm-project/clang/test/Analysis/clang-suppress/macros.cpp`
Validates suppression behavior inside macro expansions and when attributes themselves come from macros. Key macros are `WARN`, `DO_WARN`, `OUTER_WARN`, `BUGGY_BODY`, `SUPPRESS_AND_WARN`, and `MULTI_LINE_WARN`; the file depends on source-range handling through macro expansion locations. Main risk is range containment: suppression should apply by expansion location, not raw spelling location.

## `sources/llvm-project/clang/test/Analysis/clang-suppress/namespaces.cpp`
Focused namespace test for `[[clang::suppress]]`. It proves inline definitions inside an attributed namespace are suppressed, while an out-of-line member definition and a reopened namespace block without the attribute are not. Study note: namespace attributes are not “sticky” across reopenings.

## `sources/llvm-project/clang/test/Analysis/clang-suppress/nested-templates.cpp`
Large matrix for suppression propagation through nested template classes and nested methods. Important families are `TwoLevel_*`, `ThreeLevel_*`, mixed template/non-template nesting, multi-instantiation, and regression `gh_182659`; inline members inherit suppression from their lexical template class, but out-of-line definitions do not. Risk: instantiation-chain walking must not over-suppress unrelated warnings, which is exactly what the final regression guards.

## `sources/llvm-project/clang/test/Analysis/clang-suppress/statements.cpp`
Statement-level suppression coverage for blocks, `if`, loops, `switch`, `return`, single expressions, and nested suppression. The analyzer dependency is simple `warnIfReached` reachability; the file’s role is to pin down the exact AST statement scopes the attribute may annotate. Study note: `if-else` suppression applies to the whole statement, and single-statement suppression inside a method must not leak to surrounding statements.

## `sources/llvm-project/clang/test/Analysis/clang-suppress/template-methods.cpp`
Tests suppression on templated member functions in both non-template and template classes, including out-of-line definitions and template-template parameters. Key symbols are `TemplateClassWithTemplateOOLMethod`, `Box`, `SuppressedBox`, `SuppressedAdaptor`, and `UnsuppressedAdaptor`; it checks that declaration-only attributes on an out-of-line method are ignored unless repeated on the definition. Integration role: separates lexical suppression of the adaptor from independent suppression of the contained template type.

## `sources/llvm-project/clang/test/Analysis/comparison-implicit-casts.cpp`
Regression for PR12206/12510 in `SimpleSValBuilder` around fully constrained symbols and comparison result types. Functions `PR12206`, `PR12206_truncation`, and `PR12206_strlen` deliberately create symbolic expressions that fold back to constrained values and then compare them against values wider than `bool`. Study note: this is about preserving operand semantics in comparisons while still casting non-comparison results correctly.

## `sources/llvm-project/clang/test/Analysis/complex-init-list.cpp`
Minimal no-crash test for initializing `_Complex float` via brace-init. No diagnostics are expected; the file’s only integration role is ensuring analyzer expression handling accepts complex initializer lists.

## `sources/llvm-project/clang/test/Analysis/complex.c`
Exercises GNU complex-number accessors `__real__` and `__imag__` on pointers cast to integers and on complex scalar types. `f1` checks feasibility reasoning for imaginary/real parts of pointer casts; `complexFloat` and `complexInt` document the analyzer’s current imprecision after writes to complex parts. Risk/study note: reads and writes to complex subcomponents remain modeled as `UNKNOWN`.

## `sources/llvm-project/clang/test/Analysis/compound-literals.c`
Regression and precision test for C compound literals. `foo` covers a historical crash in static array initialization from a compound literal; `bar` checks region propagation through anonymous array/object literals, including pointer elements and null reasoning. Integration role is store-region modeling for temporary literal backing storage.

## `sources/llvm-project/clang/test/Analysis/concrete-address.c`
Covers `optin.core.FixedAddressDereference` on constant non-null addresses such as `1`, `7`, `0x10000`, and derived integer-pointer casts. Functions `f0`-`f9` exercise plain dereferences, field access, array subscripts, path constraints, and a noted missing function-pointer-call warning. Study note: the checker distinguishes infeasible guarded branches from real fixed-address dereferences and treats string literals as safe.

## `sources/llvm-project/clang/test/Analysis/conditional-operator.cpp`
No-crash and precision test for GNU `?:` “binary conditional” in C++. `NoCrashTest` ensures parsing/evaluation stability; `OperatorEvaluationTest` documents that the analyzer records branch notes but still yields `UNKNOWN` for the result value in this mode. Risk is incomplete C++ modeling of GNU conditional operator semantics.

## `sources/llvm-project/clang/test/Analysis/conditional-path-notes.c`
Diagnostic-path formatting test for ternary and binary conditional operators plus branch-note wording. The file checks emitted notes such as `'? condition is false'`, null initialization traces, and diagnosable vs nondiagnosable branch explanations. Integration role is output quality rather than core transfer functions.

## `sources/llvm-project/clang/test/Analysis/const-method-call.cpp`
Large regression suite for invalidation behavior after const member calls. Types `A`, `B`, `C`, `MutDerived`, `Outer`, `D1`-`DOuter`, `Outer2`, and `gh77378::callable` verify that const methods preserve ordinary fields but invalidate mutable members and pointee memory, including inherited and contained cases. Study note: several FIXME blocks pin known gaps, especially circular references and conservative evaluation inside the `gh77378` callable/lambda stack.

## `sources/llvm-project/clang/test/Analysis/constant-folding-crash.cpp`
Tiny crash regression for a `!=` return after bitwise-and and branch constraints. Purpose is stability only; no diagnostics are expected.

## `sources/llvm-project/clang/test/Analysis/constant-folding.c`
Extensive constant/range-folding testbed for arithmetic, bitwise, shifts, remainder, mixed signedness, and disequality reasoning. It exercises `clang_analyzer_eval` across many algebraic identities and range-merging scenarios, acting as a specification for the analyzer’s symbolic simplifier and constraint manager. Risk/study note: many assertions document exact intended precision boundaries, especially around unsigned wrapping and overlapping ranges.

## `sources/llvm-project/clang/test/Analysis/consteval-if.cpp`
Checks that `if consteval` and `if !consteval` branches are analyzable under C++23 and C++26. Both branches intentionally contain null dereferences; the file’s role is to ensure these newer statement forms do not suppress or skip core diagnostics.

## `sources/llvm-project/clang/test/Analysis/constraint-assignor.c`
Regression tests for constraint inference from remainder and multiplication equalities/inequalities. Key functions derive contradictions or non-zero facts from `%` expressions, including symbolic RHS and adjusted/composite LHS terms; `internal_unsigned_signed_mismatch` guards against internal signedness assertion failures. Study note: this file targets constraint assignment, not diagnosis, so many branches are designed to prove infeasibility.

## `sources/llvm-project/clang/test/Analysis/constraint_manager_conditions.cpp`
Truth-table style specification for relational/equality condition propagation. Each `comparison_*` function checks which related predicates become `TRUE`, `FALSE`, or `UNKNOWN` after assuming one comparator. Integration role: validates comparison normalization and the `CmpOpTable`; `cmp_op_table_unknownX2` specifically probes the path to the unknown tristate.

## `sources/llvm-project/clang/test/Analysis/constraint_manager_negate.c`
Tests unary negation reasoning over signed and unsigned ranges, including `INT_MIN`, midpoint unsigned values, and symbolic expressions. Important macros define exact boundary constants; the analyzer must model two’s-complement wrap behavior correctly. Study note: these are range-transfer tests, not frontend overflow warnings.

## `sources/llvm-project/clang/test/Analysis/constraint_manager_negate_difference.c`
Companion to the previous file, but for negating a difference `m - n` into `n - m`. It checks relation inversion, special cases like `INT_MIN` and unsigned wraparound, and regression `PR41588` for repeated unsigned-range queries. Integration role is binary-expression range reasoning rather than unary negation alone.

## `sources/llvm-project/clang/test/Analysis/container-modeling-no-aggressive-binary-operation-simplification-warn.cpp`
Configuration guard test for `alpha.cplusplus.ContainerModeling`. It intentionally enables the checker with `aggressive-binary-operation-simplification=false` and expects the option-compatibility error. Study note: this is a checker enablement contract, not a modeling test.

## `sources/llvm-project/clang/test/Analysis/container-modeling.cpp`
Primary regression suite for `alpha.cplusplus.ContainerModeling` and related debug helpers. It uses `clang_analyzer_container_begin/end`, `denote/express`, and `printState` with `std::vector`/`std::list` to verify symbolic begin/end updates through moves and modifiers like `push_back`, `pop_front`, etc.; the second RUN line toggles container inlining. Risk/study note: the test doubles as a textual/plist state-format contract and depends on `Inputs/system-header-simulator-cxx.h`.

## `sources/llvm-project/clang/test/Analysis/conversion-tracking-notes.c`
Tests note tracking for `alpha.core.Conversion` diagnostics. `track_assign` and `track_relational` verify the analyzer reports both the warning and the source notes that established the problematic values before lossy or sign-changing implicit conversions.

## `sources/llvm-project/clang/test/Analysis/conversion.c`
Main coverage for the conversion checker over assignments, compound assignments, arithmetic, comparisons, function calls, floating-point narrowing, and modeled libc facts. Globals `U8` and `S8` are the narrow sinks; warnings distinguish loss of sign from loss of precision. Study note: several `dontwarn*` cases define intentional checker suppressions, especially explicit casts, macros, and library-validated ranges.

## `sources/llvm-project/clang/test/Analysis/conversion.cpp`
C++ no-diagnostics companion for the conversion checker. It ensures explicit `static_cast`, constructor calls, and C++-style call sites do not spuriously trigger conversion warnings.

## `sources/llvm-project/clang/test/Analysis/copy-elision.cpp`
Large semantic test for constructor elision under C++11/C++17 and `-analyzer-config elide-constructors=false`. Namespaces cover ctor initializers, ternary branches, address-lifetime tracking through copied/moved temporaries, destructor effects, and loop/argument cases; `ELIDE` macro normalizes expectations across standards. Risk/study note: this file is both a precision suite and a dangling-address bug farm, with many expectations changing when copy elision is disabled.

## `sources/llvm-project/clang/test/Analysis/copypaste/Inputs/clone-begin-end-different-file-begin-1.inc`
Include fragment that starts a clone candidate range for cross-file clone detection. Its only role is to place the `expected-warning` at the include boundary.

## `sources/llvm-project/clang/test/Analysis/copypaste/Inputs/clone-begin-end-different-file-begin-2.inc`
Sibling include fragment providing the matching `expected-note` site for the previous clone-range test. It exists to verify diagnostics when the clone begins in different physical files.

## `sources/llvm-project/clang/test/Analysis/copypaste/Inputs/clone-begin-end-different-file-begin-macro-1.inc`
Macro-based include fragment used as the warning side of a cross-file clone-range test. It ensures macro-expanded beginnings still attach diagnostics correctly.

## `sources/llvm-project/clang/test/Analysis/copypaste/Inputs/clone-begin-end-different-file-begin-macro-2.inc`
Companion note-side macro include fragment for cross-file clone begins. Integration role is the same as the previous file but for the second occurrence.

## `sources/llvm-project/clang/test/Analysis/copypaste/Inputs/clone-begin-end-different-file-end-macro.inc`
Macro-ending include fragment containing `X`. Used so a detected clone starts in the main file and ends in an included macro-expanded file without crashing the clone checker.

## `sources/llvm-project/clang/test/Analysis/copypaste/Inputs/clone-begin-end-different-file-end.inc`
Non-macro ending include fragment containing `while (true) {}`. It is the shared tail of clone ranges that end in a different file.

## `sources/llvm-project/clang/test/Analysis/copypaste/asm.cpp`
Ensures the clone checker treats inline asm payload and volatility as meaningful differences. `foo1`, `foo2`, and `foo3` are structurally similar but must not be grouped as clones because the asm string or `volatile` modifier changes semantics.

## `sources/llvm-project/clang/test/Analysis/copypaste/attributes.cpp`
Checks that statement attributes affect clone signatures. `foo1` and `foo2` differ only by `[[clang::fallthrough]]`, and the file asserts this must be enough to avoid a clone report.

## `sources/llvm-project/clang/test/Analysis/copypaste/autogenerated_automoc.cpp`
Verifies `IgnoredFilesPattern="moc_|.*_automoc.cpp"` suppresses copy-paste diagnostics in likely autogenerated files. The body deliberately contains suspicious repeated delete logic that would otherwise warn.

## `sources/llvm-project/clang/test/Analysis/copypaste/blocks.cpp`
Confirms `alpha.clone.CloneChecker` scans Objective-C/Clang blocks in C++ mode with `-fblocks`. `BlockA` and `BlockB` are intended duplicates, so this is a direct coverage test for non-function callable literals.

## `sources/llvm-project/clang/test/Analysis/copypaste/call.cpp`
Negative tests around call expressions in clone signatures. The checker must distinguish different callees, different function-template arguments, padding-sensitive template-argument order, and it must not crash on function pointers or member calls on template instantiations.

## `sources/llvm-project/clang/test/Analysis/copypaste/catch.cpp`
Verifies that catch clause type/spelling differences prevent clone matches. `catch(int)`, `catch(...)`, and `catch(long)` should be treated as semantically distinct by the clone checker.

## `sources/llvm-project/clang/test/Analysis/copypaste/clone-begin-end-different-file.cpp`
Regression for clone detection when a matched range crosses file boundaries via `#include` and macros. Functions `f_end`, `f_begin`, `f1m`, and `f2m` pair with the `.inc` fragments to ensure diagnostic source ranges are robust and do not crash when start/end locations live in different files.

## `sources/llvm-project/clang/test/Analysis/copypaste/dbus_autogenerated.cpp`
Same ignored-file-pattern behavior as the automoc tests, but for `dbus_`-prefixed generated sources. Integration role is configuration coverage for path-based suppression.

## `sources/llvm-project/clang/test/Analysis/copypaste/delete.cpp`
Negative clone tests for delete-expression spellings. Plain `delete`, global `::delete`, and `delete[]` must not hash to the same clone signature.

## `sources/llvm-project/clang/test/Analysis/copypaste/dependent-exist.cpp`
MS extension coverage for `__if_exists` and `__if_not_exists`. Purpose is to ensure these dependent constructs participate in clone signatures without crashes or false positives.

## `sources/llvm-project/clang/test/Analysis/copypaste/expr-types.cpp`
Negative test proving operand types matter in clone detection. `foo1` and `foo2` have the same surface structure but use `int` vs `long`, so they must not be reported as clones.

## `sources/llvm-project/clang/test/Analysis/copypaste/fold.cpp`
Checks clone-signature handling of C++17 fold expressions. Differences in fold operator or pack side (`args + ...` vs `... + args`) must prevent clone matching.

## `sources/llvm-project/clang/test/Analysis/copypaste/function-try-block.cpp`
Ensures function try blocks are traversed for clone detection. Two identical non-compound function definitions using `try/catch` should still produce a duplicate warning/note pair.

## `sources/llvm-project/clang/test/Analysis/copypaste/functions.cpp`
Basic positive/negative suite for function-body clone detection. `max`/`maxClone` are the canonical clone pair; the remaining functions show that different statement kinds, comparators, or variable-use patterns break equivalence. Study note: comments emphasize clone signatures must preserve statement-class data, not just tokens.

## `sources/llvm-project/clang/test/Analysis/copypaste/generic.c`
C11 `_Generic` negative tests for clone detection. Differences in associated types or association count must prevent clones even when surrounding control flow matches.

## `sources/llvm-project/clang/test/Analysis/copypaste/labels.cpp`
Negative tests for GNU label addresses and `goto` targets. The checker currently distinguishes actual label targets but cannot normalize equivalent code with renamed labels, which is documented as a FIXME.

## `sources/llvm-project/clang/test/Analysis/copypaste/lambda.cpp`
Negative tests for lambda capture syntax in clone detection. Capture-by-copy/reference, explicit captures, and default capture modes must all affect the clone signature enough to avoid reports.

## `sources/llvm-project/clang/test/Analysis/copypaste/macro-complexity.cpp`
Tests how macro expansions contribute to clone-complexity thresholds. The file shows manual code exceeds `MinimumCloneComplexity`, equivalent macro-generated code should not, and deeply nested macros still contribute nonzero complexity. Integration role is complexity accounting, not equivalence alone.

## `sources/llvm-project/clang/test/Analysis/copypaste/macros.cpp`
Checks that macro-generated clones are grouped separately from non-macro clones because their complexity accounting differs. It also documents a current FIXME: empty macros in the AST can cause false-positive grouping behavior.

## `sources/llvm-project/clang/test/Analysis/copypaste/moc_autogenerated.cpp`
Another ignored autogenerated-file test, this time for `moc_` names. The suspicious duplicate delete is present only to prove suppression by filename pattern.

## `sources/llvm-project/clang/test/Analysis/copypaste/not-autogenerated.cpp`
Counterexample to autogenerated-file suppression. With a pattern that ignores `moc_|ui_|dbus_|.*_automoc`, this normal file must still emit the suspicious-clone warning on `delete [] p1` inside the `p2` branch.

## `sources/llvm-project/clang/test/Analysis/copypaste/plist-diagnostics-notes-as-events.cpp`
Verifies plist output when `notes-as-events=true`. The second clone location should not appear as a traditional note because it is converted into an event in the plist stream.

## `sources/llvm-project/clang/test/Analysis/copypaste/plist-diagnostics.cpp`
Baseline plist-output test for clone diagnostics. `max` and `maxClone` should appear as warning plus note in normalized plist output.

## `sources/llvm-project/clang/test/Analysis/copypaste/sub-sequences.cpp`
Checks that clone matching can align a subsequence of one function with a whole sequence in another. `max` contains extra logging before the duplicated body; the checker should still match the suffix against `maxClone`.

## `sources/llvm-project/clang/test/Analysis/copypaste/suspicious-clones.cpp`
Main suspicious-clone suite where most of a clone matches but one referenced identifier differs. It covers locals, globals, multiple possible fix suggestions, suppression interaction with `[[clang::suppress]]`, and clone groups with many candidate pairs. Risk/study note: the checker is expected to emit at most one warning per clone group while still attaching notes to all relevant peers.

## `sources/llvm-project/clang/test/Analysis/copypaste/text-diagnostics.cpp`
Text-output formatting test for clone diagnostics. It ensures the warning is duplicated into the inline source annotation and a separate note is attached to the matching clone.

## `sources/llvm-project/clang/test/Analysis/copypaste/ui_autogenerated.cpp`
Ignored autogenerated-file coverage for `ui_` prefixes. Same role as the `moc_` and `dbus_` variants.

## `sources/llvm-project/clang/test/Analysis/coverage.c`
Exercises analyzer “coverage” heuristics around functions that exhaust loop budgets versus functions that remain analyzable. Helpers like `function_which_gives_up` and `function_which_doesnt_give_up` are composed to see whether downstream leak/null/zero-div diagnostics still occur. Study note: several tests explicitly rely on the engine giving up on a path and therefore suppressing later findings.

## `sources/llvm-project/clang/test/Analysis/crash-trace.c`
Crash-recovery diagnostic-format test for analyzer stack traces. `clang_analyzer_crash()` is called through `inlined()` from `test()`, and FileCheck asserts language-specific call-stack spellings in the emitted crash report.

## `sources/llvm-project/clang/test/Analysis/cstring-plist.c`
Plist serialization regression when `alpha.unix.cstring.OutOfBounds` is disabled. `strncpy` still executes on an undersized buffer, but the normalized plist must contain no diagnostics and no file entries, proving disabled-checker silence is serialized correctly.

## `sources/llvm-project/clang/test/Analysis/cstring-ranges.c`
Tests source-range highlighting for `unix.cstring` null-argument diagnostics. The only purpose is to ensure the warning underlines the first argument of `strcpy(a, b)` precisely.

## `sources/llvm-project/clang/test/Analysis/cstring-should-not-invalidate.cpp`
Regression suite proving modeled string APIs should not unnecessarily invalidate unrelated object state. Classes derived from `Base` allocate/delete `m_ptr` around calls to `strncpy`, `strlcpy`, `strncat`, and `strlcat`; afterward `rep.b` should remain known as `initB`. Risk/study note: one dedicated class checks that real out-of-bounds behavior is still reported, so the precision gain must not hide actual cstring bugs.

## `sources/llvm-project/clang/test/Analysis/cstring-syntax-cxx.cpp`
No-crash syntax test for the cstring checker in C++ contexts. It covers operator overload declarations and a user-defined `strncat` with a nonstandard signature so the checker does not assume every matching name is the libc function.

## `sources/llvm-project/clang/test/Analysis/cstring-syntax-weird.c`
No-crash test for weird `strlcpy` declarations whose size parameter is `int`, plus enum constants as length arguments. Purpose is robustness of `unix.cstring.BadSizeArg` when signatures deviate from the expected libc prototype.

## `sources/llvm-project/clang/test/Analysis/cstring-syntax-weird2.c`
Further no-crash coverage for abnormal `strlcpy` signatures, here using a function-pointer size parameter. Passing `foo` and `&foo` should not crash or warn.

## `sources/llvm-project/clang/test/Analysis/cstring-syntax.c`
Main bad-size-argument suite for `strncat`, `strlcpy`, and `strlcat` across multiple target triples. It checks the checker’s syntax-level heuristics for obviously unsafe third arguments, including raw `sizeof(src)` misuse and offset destination pointers. Study note: these are mostly API-usage warnings, not symbolic execution bugs.

## `sources/llvm-project/clang/test/Analysis/cstring-uninitread-notes.c`
Diagnostic-path test for `alpha.unix.cstring.UninitializedRead`. `maybeWrite` conditionally skips `memcpy`, then `returning_without_writing_to_memcpy` copies from a possibly uninitialized `block`; expected notes explain both the skipped write and the partially undefined source region.

## `sources/llvm-project/clang/test/Analysis/csv2json.py`
Standalone Python helper that converts a CSV into a keyed JSON object for analyzer tests. `csv_to_json_dict()` reads the header, uses column 0 as the outer key, strips remaining fields, and returns `json.dumps`; dependencies are only stdlib `csv`, `json`, and `sys`. Risk/study note: empty-file branches call `json.dumps` without returning/printing the value, and the `exit(1)` after `raise csv.Error(...)` is dead code.

## `sources/llvm-project/clang/test/Analysis/ctor-array.cpp`
C++ constructor-array modeling suite with analyzer constructor inlining enabled. It covers arrays of PODs, default member initializers, nested arrays, placement-new, inheritance, member arrays, defaulted array members, and incomplete array initialization; `clang_analyzer_eval` pins exact initialized/uninitialized element states. Study note: comments mark current gaps, especially default initializers for array members in more complex aggregates.

## `sources/llvm-project/clang/test/Analysis/ctor-bug-path.cpp`
Bug-path note regression for constructors, aggregate init, nested init lists, structured bindings, and deep member initialization. The file ensures null-pointer provenance is preserved through copies/moves and that notes identify the correct field path such as `s.s2.s3.s4.s5.y`. Risk: many checks are about diagnostic storytelling rather than only final warnings.

## `sources/llvm-project/clang/test/Analysis/ctor-trivial-copy.cpp`
Tests trivial-copy handling and lifetime modeling for aggregates and empty structs. Key helpers are `clang_analyzer_dump_lref`, `clang_analyzer_dump_val`, `conjure`, and `clang_analyzer_printState`; the file verifies that trivial copies preserve the same lazy compound value and that store state is materialized only when fields exist. Final regression `gh153782` checks that assumptions on a field survive through returned trivial copies.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/chain.cpp`
Imported CTU support TU providing `h_chain`, `chns::chf2/chf3`, and `chcls::chf4`. It exists to create a multi-file import chain where one imported TU depends on another.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/cxxdefaultinitexpr-import.cpp`
Imported C++ TU for CTU default-initializer regression. It defines `QMultiHash`, `QDomElementPrivate`, `importee()`, and `foo::value`, combining default member initializers, heap allocation in a delegating constructor, and template statics. Study note: the point is import stability, not diagnostics.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/import.c`
Imported C TU used to exercise CTU with an internal implicit type (`__NSConstantString`) inside a reachable function. `foobar` and `testStaticImplicit` are the exported entry points; the integration risk is AST import robustness for implicit/system-defined constructs.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/inherited-default-ctor-other.cpp`
Support TU for a CTU crash regression involving inherited constructors in recursive templates. `llvm::impl`, `llvm::container`, and `clang::DeclContextLookupResult::SingleElementDummyList` are present so the importer touches a pattern that previously crashed when analyzing headers.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/invalid-ast-other.cpp`
Minimal TU containing `external()`. It is paired with an intentionally invalid/empty `.ast` file in the main test to trigger CTU load failure handling.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/lookup-name-with-space.cpp`
Support TU for CTU index parsing where the USR itself contains spaces from lambda conversion operators. Constructor `G()` creates two overload-resolved lambda-to-function-pointer conversions; study note: the test guards against parsers that split externalDefMap entries at the first space instead of by USR length.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/onego-existingdef-other.cpp`
Small support TU defining `bar()` and `other()`. Used to test one-go CTU behavior when the imported definition of `bar` is identical to an existing definition in the main TU.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/onego-indirect-other.cpp`
Support TU defining `bar()` and `other()` for indirect-import tests. Its role is to let a previous function import make `bar` known before a later top-level analysis step.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/onego-small-other.cpp`
Minimal support TU with only `bar()`. Used to show that small imported functions can still inline in CTU phase 1 even when second-phase CTU work is disabled.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/onego-toplevel-other.cpp`
Support TU with `other(int)` calling `b(1)`. It appears to be an additional one-go/top-level CTU fixture, though no matching driver test is shown in this prompt subset.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/other.c`
Core imported C TU for CTU tests. It provides `f`, `enumCheck`, macro-based null-deref `g`, inline asm `inlineAsm`, implicit `identImplicit`, unsupported `structInProto`, and `switchWithoutCases`; these definitions let main tests verify imported globals, enums, macros, asm, implicit functions, and graceful import failure. Study note: `structInProto` is intentionally unsupported by `ASTImporter`.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/other.cpp`
Main imported C++ TU for CTU tests. It exports namespace/class/member/static/virtual functions, chained imports through `h_chain`, anonymous-struct usage, macro-triggered diagnostics, many imported constant-variable forms, default-parameter context, and a delegating constructor. Integration role: this is the feature matrix backing `ctu/main.cpp` and related on-demand tests.

## `sources/llvm-project/clang/test/Analysis/ctu/Inputs/test-import-failure-import.cpp`
Stress TU for CTU import failure paths involving complicated `std`-like templates and inline namespaces. It defines `getline`, `basic_string::_M_assign`, and a small command-line object graph so the importer hits a historically problematic AST shape.

## `sources/llvm-project/clang/test/Analysis/ctu/cxxdefaultinitexpr.cpp`
Driver-side CTU regression ensuring `QDomElementPrivate::importee()` can be imported from the support TU without crashing. RUN lines build a PCH and externalDefMap, then analyze under naive CTU with no expected diagnostics.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/Inputs/bar.cpp`
Tiny imported function `bar(int) { return x + 2; }` used by CTU diagnostic tests such as import-threshold handling. Its role is purely as a simple external definition.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/Inputs/simple-extern-c.cpp`
Support TU exporting `extern "C" int foo(int)`. Used to make C and C++ USRs match while still provoking a language-mismatch CTU warning.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/Inputs/simple.cpp`
Basic C++ support TU defining `foo(int)`. Used by several CTU diagnostic tests as the simplest importable AST.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/Inputs/third.cpp`
Support TU defining `third(int)`. Paired with `foo` and `bar` in load-threshold tests so multiple AST loads can be counted.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invalid-index.cpp`
Checks parser diagnostics for malformed `externalDefMap.txt`. The call to `foo(1)` is only there to force index lookup and confirm the exact parse error message/format.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-ambiguous.cpp`
Tests ambiguous invocation-list YAML with duplicate keys. CTU should warn that multiple invocations exist for the same source path and fail import silently otherwise.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-empty.cpp`
Covers the empty invocation-list case. The comment notes a dead codepath in the implementation; in practice an empty file parses as wrong YAML format at line 1, and the test locks that behavior down.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-lookup-miss.cpp`
Valid invocation-list file but missing the referenced source path. The test ensures CTU emits the “invocation is missing” warning rather than a parser error.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-missing.cpp`
Missing-file test for `ctu-invocation-list`. A call to `foo(1)` forces `loadFromSource()` and should yield an “error opening … required by the CrossTU functionality” message.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-wrong-format-late.cpp`
Malformed invocation-list YAML on a non-first line. The first mapping entry is valid, the second is not; the test’s role is precise line-number reporting for parser diagnostics.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/invlist-wrong-format.cpp`
Root-level YAML sequence instead of mapping. This is the baseline wrong-format CTU invocation-list parser test.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/lang-dialect-mismatch.cpp`
Ensures importing a C++17 AST into a C++14 analysis TU emits a language-dialect mismatch warning. Integration role is CTU compatibility checking after the AST is otherwise loadable.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/lang-mismatch.c`
Cross-language mismatch test: importing a C++ AST into a C TU. `extern "C"` makes the USR match, so the failure specifically covers language-kind mismatch rather than symbol lookup.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/load-threshold.cpp`
Tests the `ctu-import-cpp-threshold` limit and one-time remark emission. `foo`, `bar`, and `third` are ordered so the first load succeeds, the second hits the threshold and emits a remark once, and later blocked imports fail silently even across a second entry point.

## `sources/llvm-project/clang/test/Analysis/ctu/diag/missing-index.cpp`
Verifies CTU errors cleanly when the index file itself is absent, including honoring a non-default `ctu-index-name`. The call site is just the trigger point for the expected error.

## `sources/llvm-project/clang/test/Analysis/ctu/different-triples.cpp`
Checks target-triple compatibility for imported ASTs. It builds an x86_64 AST then analyzes a PowerPC64 TU with `-Werror=ctu`, so the mismatch is promoted to an error at the call to `f(5)`.

## `sources/llvm-project/clang/test/Analysis/ctu/hdr.h`
Shared CTU helper header defining `MACRODIAG()` as `clang_analyzer_warnIfReached()`. It exists so imported macro diagnostics can be compared against local macro expansion behavior.

## `sources/llvm-project/clang/test/Analysis/ctu/implicit.c`
CTU regression for importing `testStaticImplicit` from `Inputs/import.c`. The main check is that in CTU mode `testStaticImplicit()` resolves to `4`, while single-TU mode stays `UNKNOWN`; `display-ctu-progress` also asserts that import activity occurred.

## `sources/llvm-project/clang/test/Analysis/ctu/import-threshold.c`
Sanity check that both `ctu-import-threshold` and `ctu-import-cpp-threshold` are recognized analyzer config options. No analysis content beyond option parsing.

## `sources/llvm-project/clang/test/Analysis/ctu/import-type-decl-definition.c`
Split-file regression ensuring CTU can import a function whose parameter uses a forward-declared struct type completed only in the external TU. The CHECK line looks for “CTU loaded AST file”, so the main point is successful type-definition import, not diagnostics.

## `sources/llvm-project/clang/test/Analysis/ctu/inherited-default-ctor.cpp`
Driver test for the inherited-constructor crash case using `-analyzer-opt-analyze-headers`. It imports `DeclContextLookupResult::SingleElementDummyList` from the support TU and asserts header analysis plus CTU load do not crash.

## `sources/llvm-project/clang/test/Analysis/ctu/invalid-ast.cpp`
CTU failure-path test for an invalid precompiled AST file. It intentionally points the index to an empty `.ast`, expects stderr to mention failure to load, and checks the user-facing call-site error on `external()`.

## `sources/llvm-project/clang/test/Analysis/ctu/lookup-name-with-space.cpp`
End-to-end driver for the space-containing-USR support TU. It writes explicit externalDefMap entries with two lambda conversion operators, builds a PCH, and verifies CTU index parsing/loading succeeds despite spaces in the USR payload.

## `sources/llvm-project/clang/test/Analysis/ctu/main.c`
Primary C-side CTU feature test. It imports functions from `Inputs/other.c` to validate globals, enums, asm, macro-originated bugs, implicit function handling, unsupported import diagnostics (`structInProto`), and a switch-without-cases crash regression; dual `newctu`/`oldctu` prefixes compare the newer two-phase design with prior all-inline behavior.

## `sources/llvm-project/clang/test/Analysis/ctu/main.cpp`
Primary C++ CTU feature matrix. It drives imported free functions, namespace members, class/static/virtual members, chained imports, anonymous structs, macro diagnostics, imported constants/aggregates/unions, incomplete default parameters, and delegate constructors; separate verify prefixes distinguish new two-phase CTU from old one-go behavior. Study note: many expectations are paired `TRUE`/`UNKNOWN` to document exactly where CTU adds precision over single-TU analysis.

## `sources/llvm-project/clang/test/Analysis/ctu/missing-ast.cpp`
Like `invalid-ast.cpp`, but the referenced AST file is simply missing. It verifies both stderr reporting from the loader and the surfaced “Failed to load external AST source” error at the call site.

## `sources/llvm-project/clang/test/Analysis/ctu/on-demand-parsing.c`
Linux-only CTU test using source-based on-demand parsing via `compile_commands.json` and `invocations.yaml` rather than prebuilt PCHs. It mirrors the C coverage from `ctu/main.c` and confirms imported semantics, macro diagnostics, implicit function behavior, and unsupported import failure under the on-demand pathway.

## `sources/llvm-project/clang/test/Analysis/ctu/on-demand-parsing.cpp`
Linux-only C++ on-demand CTU counterpart to `ctu/main.cpp`. It loads `Inputs/other.cpp` and `Inputs/chain.cpp` from source via invocation metadata and verifies the same imported functions, namespace/class members, virtual dispatch, chain calls, and macro diagnostics.

## `sources/llvm-project/clang/test/Analysis/ctu/onego-existingdef.cpp`
Regression for one-go CTU when an imported function definition already exists identically in the main TU. `baruser()` calls local `bar()` after importing `other()`, and the analyzer must not bifurcate or conservatively evaluate `bar`; all modes should still prove division by zero.

## `sources/llvm-project/clang/test/Analysis/ctu/onego-indirect.cpp`
Tests indirect CTU import reuse across top-level analyses. `adirectbaruser()` imports `bar()` first; later `baruser()` should sometimes see `bar` as imported and therefore yield both `TRUE` and `UNKNOWN` possibilities depending on bifurcation. Integration role is scheduling/state behavior of the CTU worklist.

## `sources/llvm-project/clang/test/Analysis/ctu/onego-small.cpp`
Checks that a small imported function can inline during CTU phase 1 even when CTU worklist execution is effectively disabled by node limits. `ctu-phase1-inlining=none` should leave `bar()` as `UNKNOWN`, while `small` should prove `y == 0`; the progress check also ensures the AST was loaded.
