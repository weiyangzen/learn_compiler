## `sources/llvm-project/clang/test/Index/nested-binaryoperators.cpp`
Purpose: stress-test libclang indexing of a very deep boolean expression tree built from chained `||`, nested range checks, and equality tests inside `foo(uint c)`. The `RUN` line drives `c-index-test -test-load-source`, and the huge `CHECK` block verifies exact AST cursor kinds, operator nesting/extents, and leaf references/literals.

Important symbols/configuration: `typedef unsigned int uint;`, `int foo(uint c)`, and the single giant `return` expression. Dependencies are only `c-index-test` and `FileCheck`; integration is with Clang’s indexer AST shape/extent regression suite. Main risk is brittleness: line/column-sensitive checks and the extremely long expression make maintenance noisy, but that is also the point of the test.

Study notes: this is about cursor decomposition, not semantic correctness of Unicode classification. Duplicate ranges near the end are visible in-source and likely intentional to preserve a known tree shape.

## `sources/llvm-project/clang/test/Index/nullability.c`
Purpose: verify that libclang exposes nullability qualifiers as attributed types rather than collapsing everything to plain pointers. The file defines one plain pointer and four nullability-annotated pointer globals.

Important symbols/configuration: `_Nonnull`, `_Nullable`, `_Null_unspecified`, `_Nullable_result`, plus `CINDEXTEST_INCLUDE_ATTRIBUTED_TYPES=1` to force attributed-type printing. Dependencies are Clang nullability syntax support, `c-index-test -test-print-type`, and `FileCheck`. Risk is mostly API-surface drift: if attributed-type printing or nullability spellings change, checks fail immediately.

Study notes: the checks distinguish `typekind=Attributed`, `nullability=...`, `canonicaltype=int *`, and `modifiedtype=int *`, so this file is specifically guarding libclang type-introspection fidelity.

## `sources/llvm-project/clang/test/Index/openmp-split.c`
Purpose: validate indexing support for the OpenMP 6.0 `#pragma omp split` directive. The body is minimal so the test isolates directive cursor emission.

Important symbols/configuration: `#pragma omp split counts(3, omp_fill)`, `-fopenmp=libomp`, and `-fopenmp-version=60`. Dependencies are OpenMP parsing in Clang plus `c-index-test`; integration target is the `OMPSplitDirective` cursor and attached integer literal / `ForStmt`. Risk is version sensitivity: this only makes sense when Clang recognizes the OpenMP 6.0 directive spelling.

Study notes: only the literal `3` is checked, not `omp_fill`, so the regression target is primarily directive presence and source extent.

## `sources/llvm-project/clang/test/Index/openmp-stripe.c`
Purpose: verify libclang indexing for OpenMP 6.0 `#pragma omp stripe`. It mirrors the split/tile tests with a single loop and one clause argument.

Important symbols/configuration: `#pragma omp stripe sizes(5)` with `-fopenmp=libomp -fopenmp-version=60`. Dependencies are OpenMP parser support and `c-index-test`; integration is the `OMPStripeDirective` cursor plus `IntegerLiteral` and `ForStmt` children. Risk is the same line/column brittleness and OpenMP-version coupling.

Study notes: this is a narrowly-scoped cursor-kind regression test, not a semantic execution test.

## `sources/llvm-project/clang/test/Index/openmp-tile.c`
Purpose: confirm that libclang indexes `#pragma omp tile` and its `sizes(5)` clause. The loop is intentionally trivial.

Important symbols/configuration: `#pragma omp tile sizes(5)` and `c-index-test -test-load-source`. Dependencies are Clang OpenMP parsing and `FileCheck`; integration is the `OMPTileDirective` cursor shape. Risk is limited to directive spelling or AST extent changes.

Study notes: unlike the split/stripe tests, this one does not pass `-fopenmp-version=60`, suggesting `tile` is expected in the default enabled OpenMP support path used here.

## `sources/llvm-project/clang/test/Index/overrides.cpp`
Purpose: test libclang’s override tracking for virtual methods, including multiple base subobjects and out-of-line definitions. The class graph is small but chosen to create one override of `g` and one method `D::f` overriding both `A::f` and `B::f`.

Important symbols/configuration: `A::f`, `B::f`, `B::g`, `C : B, A`, `D : C`, pure virtual `E::h`, and template member `E::i`. Dependencies are C++ virtual dispatch semantics and `c-index-test`; integration role is emitting `[Overrides @...]` metadata on method cursors. Risk is low but the multiple-inheritance case is exactly where override reporting can regress.

Study notes: the file also checks that a function template member is indexed as `FunctionTemplate`, separate from virtual-method handling.

## `sources/llvm-project/clang/test/Index/overriding-ftemplate-comments.cpp`
Purpose: exercise documentation inheritance/remapping for redeclared function templates whose later declarations omit comments and sometimes rename template parameters. The test ensures generated comment XML remains valid and that comment text is attached to the redeclaration’s parameter names/order.

Important symbols/configuration: multiple `comment_to_html_conversion_*` template declarations with Doxygen `\tparam`/`\param` blocks, `-comments-xml-schema=...comment-xml-schema.rng`, and both positive `CHECK` plus `WRONG-NOT: CommentXMLInvalid`. Dependencies are Clang comment parsing, XML emission, template USR stability, and `FileCheck`. Main risk is high brittleness: exact XML serialization, whitespace/newlines in `<Declaration>`, and parameter-name remapping are all asserted.

Study notes: the interesting integration point is not C++ overload resolution but comment association by USR across redeclarations, including template-template parameters and extra undocumented names like `UUU`.

## `sources/llvm-project/clang/test/Index/paren-type.c`
Purpose: verify that parenthesized declarators do not distort libclang’s reported type or type declaration. It covers both a plain `int` and a typedef-based declaration.

Important symbols/configuration: `extern int (VariableWithParentheses);`, `typedef int MyTypedef;`, and `extern MyTypedef (VariableWithParentheses2);`. Dependencies are `c-index-test -test-print-type` and `-test-print-type-declaration`. Risk is modest: parsing of parenthesized declarators is standard C, but type-printing code could incorrectly introduce extra canonical info or lose typedef identity.

Study notes: the first variable intentionally should not print a `canonicaltype`, while the second should preserve `typekind=Typedef` and link to `MyTypedef`.

## `sources/llvm-project/clang/test/Index/parse-all-comments.c`
Purpose: regression suite for `-fparse-all-comments`, distinguishing ordinary comments, Doxygen comments, trailing/leading comment merging, and behavior through direct parse vs PCH reload. The code payload is a catalog of comment placement patterns around declarations.

Important symbols/configuration: the `HEADER` guard split, many `notdoxy*` / `trdoxy*` declarations, PCH generation via `c-index-test -write-pch`, direct parse with XML schema validation, and mirrored checks against PCH-loaded output. Dependencies are Clang raw-comment parsing, comment-to-decl attachment rules, PCH serialization, and `FileCheck`. Risks are high check brittleness and sensitivity to any changes in comment-merging heuristics.

Study notes: several `CHECK-NOT` assertions are as important as the positive checks; this file documents edge cases where comments must not migrate to adjacent declarations.

## `sources/llvm-project/clang/test/Index/pch-depending-on-deleted-module.c`
Purpose: ensure a PCH that depends on a module fails predictably after the underlying `.pcm` is deleted. The source itself is trivial; the behavior under test is serialized dependency recovery.

Important symbols/configuration: `#include "a.h"`, `%clang_cc1` with `-fmodules -fimplicit-module-maps -fdisable-module-hash`, explicit deletion of `%t/modules-cache/LibA.pcm`, then `-verify-pch` and `c-index-test -include-pch`. Dependencies are Clang modules, PCH deserialization, and `c-index-test` error propagation. Risk is environment dependence on module cache layout, partly controlled here by `-fdisable-module-hash`.

Study notes: expected outputs distinguish compiler-side failure (`module file ... not found`) from libclang-side failure (`AST deserialization error occurred`).

## `sources/llvm-project/clang/test/Index/pch-from-libclang.c`
Purpose: check interoperability between PCH files created by libclang and then consumed by clang, and vice versa. The test also exercises compiler-errors-in-PCH handling.

Important symbols/configuration: split header/body via `HEADER`, intentional bad declaration `undeclared_type`, `c-index-test -write-pch`, clang `-include`, matching module cache path, fixed triple, `-fallow-pch-with-compiler-errors`, and Darwin-only requirement/XFAIL. Dependencies are PCH format compatibility, module context hashing, and detailed preprocessing record behavior. Risk is high environmental sensitivity: comments explicitly note path normalization/resource-dir hash matching.

Study notes: the runtime assertion is a `MemberRefExpr=x` in the body, proving the reused PCH still yields usable AST/index data despite originating from a different producer.

## `sources/llvm-project/clang/test/Index/pch-opaque-value.cpp`
Purpose: verify that libclang can produce a stable USR/extent for an opaque value introduced by a catch-by-value exception variable when loaded from PCH. The source is minimal around `catch (S e)`.

Important symbols/configuration: `struct S` with constructors/destructor, `void f()` containing `catch (S e)`, `c-index-test -write-pch`, and `-test-load-tu-usrs`. Dependencies are C++ exception AST serialization and USR generation. Risk is narrow but subtle: exception variables can be represented differently from ordinary parameters/locals.

Study notes: the `CHECK` key `c:pch-opaque-value.cpp@86@F@f#@e` is specifically guarding the catch variable’s serialized identity.

## `sources/llvm-project/clang/test/Index/pch-warn-as-error-code-split.cpp`
Purpose: ensure warnings in the current source still behave correctly when an included header had a warning promoted to error during PCH/indexing-related flows. The visible body tests uninitialized-variable diagnostics after including a header with an unused local.

Important symbols/configuration: `env CINDEXTEST_EDITING=1`, flags `-Wuninitialized -Werror=unused`, include of `pch-warn-as-error-code-split.h`, local `x1/x2`, and `foo_head()`. Dependencies are libclang editing mode, diagnostic preservation across preamble/header processing, and standard warning groups. Risk is diagnostic-order brittleness.

Study notes: the key assertion is that `unused variable 'x'` is still an error from the header, but `x1` remains a warning rather than cascading into undeclared-identifier fallout.

## `sources/llvm-project/clang/test/Index/pch-warn-as-error-code-split.h`
Purpose: header-side trigger for the warning-as-error scenario used by the paired `.cpp` test. It deliberately defines a static function with an unused local.

Important symbols/configuration: `static void foo_head() { int x; }`. Dependencies are only the consumer test and warning flags supplied externally. Risk is intentionally simple: any header edit that uses `x` would invalidate the paired diagnostic test.

Study notes: this file exists purely as diagnostic stimulus, not as an independent behavior check.

## `sources/llvm-project/clang/test/Index/pch-warn-as-error-code.cpp`
Purpose: single-file variant of the warning-as-error/PCH interaction test, using `#ifndef HEADER` to emit a header PCH and then include it back into the `#else` body. It checks the same diagnostic separation as the split-file variant.

Important symbols/configuration: `c-index-test -write-pch %t.head.h.pch %s`, then reload with `-include %t.head.h`, warning flags `-Wuninitialized -Werror=unused`, and the `HEADER` conditional. Dependencies are PCH creation from the same file, clang diagnostics, and libclang parsing. Risk is again diagnostic formatting/order sensitivity.

Study notes: this version confirms the behavior does not depend on a physically separate header file.

## `sources/llvm-project/clang/test/Index/pch-with-errors.c`
Purpose: verify that indexing/parsing can still work with a PCH built from erroneous code when explicitly allowed, and that normal clang rejects such PCHs unless `-fallow-pch-with-compiler-errors` is used. The header half intentionally contains many errors and incomplete constructs.

Important symbols/configuration: bad include `"blahblah.h"`, conflicting `erroneous` declarations, incomplete types used as fields/params, malformed `struct S`, split `#ifndef HEADER`, `c-index-test -write-pch`, `-index-file`, and clang-side failure checks. Dependencies are error-tolerant PCH handling, indexing under invalid ASTs, and `-detailed-preprocessing-record`. Risk is that any parser recovery change may alter whether downstream `foo`/`erroneous` references remain indexable.

Study notes: the file distinguishes three behaviors: tolerant libclang parse/index, hard clang rejection of erroneous PCH, and graceful error on nonexistent source input.

## `sources/llvm-project/clang/test/Index/pr20320.cpp`
Purpose: reproduction harness for a reparse bug (`pr20320`) in editing mode. The `.cpp` only includes the header; all semantic interest is in reparsing the template specializations from the header multiple times.

Important symbols/configuration: `env CINDEXTEST_EDITING=1 c-index-test -test-load-source-reparse 5 local -x c++ %s` and `#include "pr20320.h"`. Dependencies are libclang reparse infrastructure and the included header. Risk is entirely regression-oriented: failures would likely be crashes or stale preamble state during repeated reparses.

Study notes: no `CHECK` output means success is “does not crash/fail.”

## `sources/llvm-project/clang/test/Index/pr20320.h`
Purpose: provide the template-specialization pattern that triggered the reparse issue. It defines two explicit specializations of `S` for `::Number::One` and `::Number::Two`.

Important symbols/configuration: `template<> struct S< ::Number::One> { };` and the analogous `Two` specialization. Dependencies are undeclared in this prompt; the file relies on surrounding test infrastructure not shown here. Risk is that the source is intentionally incomplete out of context, so its only safe interpretation is “problematic syntax shape for reparse,” not full standalone validity.

Study notes: the leading `::Number::...` qualified non-type template arguments are the likely stress point.

## `sources/llvm-project/clang/test/Index/pragma-diag-reparse.c`
Purpose: confirm that pragma-based diagnostic state survives reparsing in editing mode and does not break indexing. The code toggles warning suppressions globally and within a push/pop block.

Important symbols/configuration: `#pragma clang diagnostic ignored`, `push`, `pop`, include of `"pragma_disable_warning.h"`, local `int x=0;`, and `-Wall -Werror` under `CINDEXTEST_FAILONERROR=1`. Dependencies are pragma diagnostic handling in the preamble/reparse pipeline. Risk is state leakage across reparses or into later code regions.

Study notes: the check only asserts the indexed `VarDecl=x`; the real guard is the absence of fatal diagnostics despite warning-as-error mode.

## `sources/llvm-project/clang/test/Index/preamble-assume-nonnull.c`
Purpose: smoke-test that `#pragma clang assume_nonnull` in the preamble does not produce errors in libclang editing mode. The code is intentionally tiny.

Important symbols/configuration: `#pragma clang assume_nonnull begin/end` around `void foo(int *x);` and `--implicit-check-not "error:"`. Dependencies are nullability pragma parsing and preamble construction. Risk is limited to preamble-state handling around pragma scopes.

Study notes: there is no AST-content assertion; success is purely “parse cleanly under libclang.”

## `sources/llvm-project/clang/test/Index/preamble-conditionals-crash.cpp`
Purpose: regression test for preamble reparse around macro expansion inside conditional structure, specifically to avoid crashes. The file defines `FOO` as `int aba;` and expands it in the guarded region.

Important symbols/configuration: `CINDEXTEST_EDITING=1`, `-test-load-source-reparse 5`, `macro expansion=FOO`, and `VarDecl=aba`. Dependencies are preamble conditional tracking, macro-expansion indexing, and reparse stability. Risk is stale preamble boundaries causing either crashes or lost macro-origin extents.

Study notes: the `CHECK` confirms both the macro expansion cursor and the synthesized variable declaration remain visible after reparses.

## `sources/llvm-project/clang/test/Index/preamble-conditionals-inverted-with-error.cpp`
Purpose: verify that an inverted/unterminated conditional in the preamble path reports a clean diagnostic rather than crashing. The file intentionally leaves `#ifdef FOO_H` unmatched.

Important symbols/configuration: editing-mode reparse and expected diagnostic `error: unterminated conditional directive`. Dependencies are preprocessor conditional tracking during reparses. Risk is mostly diagnostic location stability.

Study notes: this is a negative test; the code is intentionally malformed.

## `sources/llvm-project/clang/test/Index/preamble-conditionals-inverted.cpp`
Purpose: smoke-test reparse behavior with an `#ifdef` block preceding ordinary code, where the guarded section is skipped because `FOO_H` is undefined. It asserts absence of errors.

Important symbols/configuration: one skipped `foo()` definition inside the `#ifdef`, followed by active `int foo() { return 0; }`. Dependencies are conditional-skipping logic in preamble reuse. Risk is low but targets stale-skip-state bugs.

Study notes: no AST checks; success criterion is clean reparsing.

## `sources/llvm-project/clang/test/Index/preamble-conditionals-skipping.cpp`
Purpose: ensure reparsing handles paired skipped `extern "C"` guards cleanly when the condition is false. This is another preamble conditional-structure stability test.

Important symbols/configuration: two `#ifdef MYCPLUSPLUS` blocks around `extern "C" {}` and a plain `main()`. Dependencies are preprocessor skipping and preamble boundary correctness. Risk is mismatched brace accounting if skipped conditional regions are mishandled.

Study notes: the file is syntactically simple but shaped to exercise skipped-language-linkage constructs.

## `sources/llvm-project/clang/test/Index/preamble-conditionals.cpp`
Purpose: baseline positive test for a simple header-guard-shaped preamble in editing mode. It checks only that parsing stays error-free.

Important symbols/configuration: `#ifndef FOO_H / #define FOO_H / void foo(); / #endif` with `c-index-test -test-load-source`. Dependencies are preamble construction with commonplace include-guard patterns. Risk is minimal; this acts as a sanity anchor for more pathological conditional tests.

Study notes: no AST assertion is needed because the scenario is meant to be boring and stable.

## `sources/llvm-project/clang/test/Index/preamble-reparse-chained.c`
Purpose: verify reparsing with a precompiled header plus chained includes still exposes declarations from both included headers. The file itself just includes `"a.h"` and `"b.h"` and uses `A` and `B`.

Important symbols/configuration: prebuild `%t.h.pch` from `%S/Inputs/a.h`, then reparse with `-include %t.h` and explicit `-I%S/Inputs`. Dependencies are PCH inclusion, ordinary includes after the preamble, and type visibility during reparses. Risk is duplicate/missing declarations when preamble state and source includes overlap.

Study notes: checks target `TypedefDecl=A` from `a.h` and `TypedefDecl=B` from `b.h`, proving both sources survive chaining.

## `sources/llvm-project/clang/test/Index/preamble-reparse-cmd-define.c`
Purpose: ensure reparsing with command-line macro definitions and remapped unsaved files remains error-free. The body simply returns `x`, expecting the included header to supply it.

Important symbols/configuration: prior PCH from `%s.h`, reparse with `CINDEXTEST_REMAP_AFTER_TRIAL=1`, `-remap-file=%s,%s.remap`, `-include %t.h`, and `-D CMD_MACRO=1`. Dependencies are command-line define persistence across preamble rebuild/reuse and unsaved-file remapping. Risk is configuration drift between trial parse and actual parse.

Study notes: the only asserted output is absence of `error:`.

## `sources/llvm-project/clang/test/Index/preamble-reparse-cmd-define.c.h`
Purpose: provide the single declaration needed by the paired command-line-define reparse test. It makes `x` resolvable.

Important symbols/configuration: `extern int x;`. Dependencies are entirely external to the paired `.c` test. Risk is none beyond accidental edits changing the symbol name/type.

Study notes: it exists to keep the main test focused on preamble/remap behavior rather than declaration content.

## `sources/llvm-project/clang/test/Index/preamble-reparse-import.m-1.h`
Purpose: helper header for an Objective-C import reparse scenario, designed to detect duplicate parsing via macro guard side effects. It emits `#error parsed twice` if `PARSED2` is already set.

Important symbols/configuration: `#ifdef PARSED2`, `#error parsed twice`, `#define PARSED2 1`. Dependencies and consumer file are not shown in this prompt, so only the header’s self-checking role is visible. Risk is deliberate: multiple inclusion/reparse without proper import semantics should trip the error.

Study notes: this is a sentinel file, not a standalone test.

## `sources/llvm-project/clang/test/Index/preamble-reparse-import.m-2.h`
Purpose: same pattern as `m-1.h`, but for macro `PARSED`. It is another duplicate-parse sentinel.

Important symbols/configuration: `#ifdef PARSED`, `#error parsed twice`, `#define PARSED 1`. Dependencies are external to this prompt. Risk/role match the previous helper header.

Study notes: these files are designed for import idempotence checks, not API behavior.

## `sources/llvm-project/clang/test/Index/preamble-reparse-import.m-3.h`
Purpose: thin wrapper that `#import`s `preamble-reparse-import.m-2.h`, presumably to exercise transitive import behavior. By using `#import`, it expects one-time inclusion semantics.

Important symbols/configuration: `#import "preamble-reparse-import.m-2.h"`. Dependencies are Objective-C preprocessor/import handling and the sentinel behavior in `m-2.h`. Risk is that incorrect reparse/import caching would cause duplicate-parse errors downstream.

Study notes: all semantics here are delegated to the imported helper.

## `sources/llvm-project/clang/test/Index/preamble-reparse-warn-end-of-file.c`
Purpose: ensure repeated reparses of a file ending mid-function report clean diagnostics without suppressing the already-indexed declaration. The file intentionally ends after `void test() {`.

Important symbols/configuration: temporary empty header include, `-test-load-source-reparse 2`, stdout checks for `FunctionDecl=test`, and stderr checks for repeated `expected '}'`. Dependencies are recovery from EOF syntax errors in reparse mode. Risk is duplicated or unstable diagnostics, or lost AST nodes.

Study notes: this file proves libclang can still index the function declaration start even when the body is incomplete.

## `sources/llvm-project/clang/test/Index/preamble-reparse-warn-macro.c`
Purpose: check that macro redefinition warnings survive reparsing and produce no fix-its. The file defines `MAC`, includes an empty header, declares a function, then redefines `MAC`.

Important symbols/configuration: `#define MAC 1`, later `#define MAC 2`, `-test-load-source-reparse 2`, and expected warning plus note. Dependencies are preamble reuse, macro table state, and diagnostic reporting. Risk is warning duplication or missing “previous definition” source linkage.

Study notes: the assertion `Number FIX-ITs = 0` is part of the regression surface.

## `sources/llvm-project/clang/test/Index/preamble-reparse.c`
Purpose: minimal remapped-file reparse test. It reparses `%S/Inputs/preamble-reparse-1.c` while remapping it to `%S/Inputs/preamble-reparse-2.c`, then checks that the original-file declaration is still indexed as expected.

Important symbols/configuration: `-remap-file=...1.c,...2.c`, `-test-load-source-reparse 5`, and `CHECK: VarDecl=x`. Dependencies are unsaved/remapped file support and reparse state management. Risk is stale file identity or remap application bugs.

Study notes: the test is intentionally tiny because the behavior under test is file remapping, not C semantics.

## `sources/llvm-project/clang/test/Index/preamble.c`
Purpose: broad preamble regression test covering included PCH usage, reparse indexing into included headers, diagnostics from included code, unused-macro warnings, and code completion after preamble construction. The local function body intentionally omits a semicolon after `x = MACRO_USED`.

Important symbols/configuration: includes `prefix.h`, `preamble.h`, `preamble-with-error.h`; defines `MACRO_UNUSED`/`MACRO_USED`; writes a PCH from `%S/Inputs/prefix.h`; reparses with `-Wunused-macros`; then runs code completion at line 11. Dependencies are preamble reuse, inclusion of erroneous headers, macro-tracking diagnostics, and code-completion merging. Risk is high because it spans multiple libclang subsystems and depends on external headers not shown here.

Study notes: visible checks prove AST nodes from `preamble.h` are indexed, diagnostics from header type mismatch surface, and code completion still offers both preamble and main-file symbols.

## `sources/llvm-project/clang/test/Index/preamble_macro_template.cpp`
Purpose: test preamble reparse with template instantiation/macros in an included header, specifically under `-fno-delayed-template-parsing`. The main file just explicitly instantiates `foo(int *)` and defines `main`.

Important symbols/configuration: PCH from `%S/Inputs/preamble_macro_template.h`, explicit instantiation `template void foo(int *);`, and checks for specialization details plus cast expressions originating in the header. Dependencies are template instantiation visibility across precompiled preambles and parsing mode flags. Risk is that delayed-template-parsing differences could hide or defer AST nodes unexpectedly.

Study notes: the checks confirm the included header emits a fully materialized specialization AST, not just a declaration.

## `sources/llvm-project/clang/test/Index/print-bitwidth.c`
Purpose: verify libclang’s bit-field width reporting for named, unnamed, and zero-width fields, and that ordinary fields are excluded. The file uses both a union and a struct containing it.

Important symbols/configuration: `union S` with bit-fields `ac`, anonymous width fields, `clock`, `flag`; `struct X` with bit-fields `light`, `toaster`, plus ordinary `count` and `stat`; `c-index-test -test-print-bitwidth`. Dependencies are C bit-field layout metadata and libclang field introspection. Risk is low but zero-width anonymous fields are a classic corner case.

Study notes: `CHECK-NOT` on `count` and `stat` makes the scope precise: only bit-field declarations should print widths.

## `sources/llvm-project/clang/test/Index/print-cxx-manglings.cpp`
Purpose: cross-target regression test for plural mangling emission from libclang for constructors, destructors, and virtual method thunks. It compares Itanium, Mach-O-prefixed Itanium, and MSVC encodings.

Important symbols/configuration: structs `s`, `t`, `u`, `v`, `w`, `x`, `y`; targets `i686-pc-linux-gnu`, `i686-apple-darwin`, `i686-pc-windows`; and `-test-print-manglings`. Dependencies are ABI-specific manglers, destructor variants (`D0/D1/D2`), and thunk generation for multiple inheritance (`y::m`). Risk is platform/ABI drift; this is ABI-tooling-relevant and intentionally exact.

Study notes: unlike the singular mangle test, this file expects multiple mangled names per entity when ABI rules create aliases or thunks.

## `sources/llvm-project/clang/test/Index/print-display-names.cpp`
Purpose: verify user-facing display names and “pretty” cursor printing for templates, explicit instantiations, and specializations. It compares `all-display` output with terse pretty-printing policy output.

Important symbols/configuration: `ClassTmpl`, typedef `Integer`, explicit class instantiation, `f`, templated `g`, and specialization `g<int>`. Dependencies are libclang display-name formatting and template argument rendering. Risk is output-format sensitivity more than semantic instability.

Study notes: this file is useful for understanding the distinction between canonical cursor identity and presentation-layer formatting.

## `sources/llvm-project/clang/test/Index/print-mangled-name.cpp`
Purpose: verify the singular mangled-name query for overloaded functions and `extern "C"` naming across Itanium, Mach-O, and Microsoft targets. It also checks that plain struct declarations have no mangled name.

Important symbols/configuration: overloads of `foo`, `struct S`, `foo(S, S&)`, and `extern "C" int foo(int);`, with three target-specific PCH runs and `-test-print-mangle`. Dependencies are target ABI mangling and language linkage rules. Risk is medium: overload sets and C linkage are standard places where mangling APIs regress.

Study notes: the `StructDecl ... mangled=]` checks intentionally assert “no mangled symbol” for record declarations.

## `sources/llvm-project/clang/test/Index/print-type-cxx11.cpp`
Purpose: confirm libclang prints C++11 ref-qualifiers on member function types. The class provides both lvalue- and rvalue-qualified overloads of `f`.

Important symbols/configuration: `void f() & {};` and `void f() && {};`, `-std=c++11`, and expected `lvalue-ref-qualifier` / `rvalue-ref-qualifier` markers. Dependencies are C++11 function type modeling in libclang. Risk is low but these qualifiers are easy to drop in formatted type output.

Study notes: both methods share the same name/signature shape, so the ref-qualifier is the distinguishing type feature under test.

## `sources/llvm-project/clang/test/Index/print-type-declaration.cpp`
Purpose: verify `-test-print-type-declaration` for deduced `auto` variables and both regular and scoped enums. The code uses a local `Test` value/copy and defines two enum forms.

Important symbols/configuration: `auto a = Test();`, `auto b = a;`, `enum RegularEnum {};`, `enum class ScopedEnum {};`. Dependencies are type-declaration lookup through deduced types and enum declarations. Risk is modest: deduced `auto` must still resolve back to `Test`.

Study notes: the scoped-enum check also preserves `(scoped)` metadata in addition to `typedeclaration=ScopedEnum`.

## `sources/llvm-project/clang/test/Index/print-type-size.c`
Purpose: check field `sizeof`, `alignof`, and `offsetof` reporting for flexible array members in ordinary structs, anonymous structs, and anonymous unions. The file is targeted to `x86_64-pc-linux-gnu`.

Important symbols/configuration: `struct Foo`, `struct Bar` with anonymous sub-struct, `struct Baz` with anonymous union, and `-test-print-type-size`. Dependencies are Clang record-layout calculations and libclang exposure of non-constant/incomplete array sizes (`sizeof=-2`). Risk is layout-sensitive but constrained by a fixed target triple.

Study notes: offsets like `64/0` and `128/64` show hierarchical offsets within anonymous aggregates, which is the nontrivial part here.

## `sources/llvm-project/clang/test/Index/print-type-size.cpp`
Purpose: large regression suite for libclang size/alignment/offset reporting across C++ records, inheritance, anonymous aggregates, incomplete types, packed attributes, VLAs, templates, and crash-prone invalid code. It compares 64-bit Linux against 32-bit Darwin layouts.

Important symbols/configuration: namespaces `basic`, `Incomplete`, `Sizes`, `Test1`, `Test2`, `Test3`, `NotConstantSize`, `CrashTest`; many classes/structs/unions with inheritance and bit-fields; target-specific `CHECK64`/`CHECK32`. Dependencies are Clang AST record layout, target ABI rules, invalid/incomplete type recovery, and libclang size-query APIs. Risk is high: this is an ABI-heavy golden test with many line-sensitive layout expectations.

Study notes: several checks intentionally cover invalid or incomplete constructs with sentinel values like `offsetof=-1/0`, `sizeof=-4`, or missing definitions, so the regression surface includes crash resistance as much as correct layout.

## `sources/llvm-project/clang/test/Index/print-type.c`
Purpose: comprehensive C-side type-printing regression test covering function types, typedefs, arrays, function pointers, vectors, elaborated types, anonymous records, atomics, and expression/result typing. The function `f` provides a rich AST for expression-level checks.

Important symbols/configuration: typedefs `FooType`, `OtherType`, `ArrayType`, vector typedef `int4_t`, enum/struct elaborated-return functions, anonymous structs `foo` and `bar`, anonymous parameter struct in `fun`, and `_Atomic(unsigned long) aul`. Dependencies are libclang `-test-print-type` and Clang’s C type system. Risk is broad but intentional: many different `typekind` and canonicalization paths are asserted.

Study notes: this file is effectively a type-introspection catalog; anonymous-record metadata (`isAnon`, `isAnonRecDecl`, `nbFields`) is a notable integration detail.

## `sources/llvm-project/clang/test/Index/print-type.cpp`
Purpose: C++ counterpart to `print-type.c`, covering templates, aliases, dependent arrays, member pointers, namespace-qualified elaborated types, `auto`/`decltype(auto)`, anonymous members, inline namespaces, and template-argument reporting. It is one of the densest libclang type-printing regression files in this group.

Important symbols/configuration: namespaces `outer`/`inner`, templates `Foo`, `Baz`, `Qux`, overloaded `tbar`, `Blob`, `TypeAlias`, `Specialization`, alias chains, anonymous members in `X`, anonymous namespace, and `InlineNS`. Dependencies are libclang `-test-print-type`, C++14 type deduction, template canonicalization, and rich cursor metadata such as `templateargs/N`, `pointeetype`, `nbFields`, `isInlineNamespace`. Risk is high because many advanced language features are asserted textually.

Study notes: several declarations are intentionally invalid or odd (`void c;`, `plopplop;`) in `CrashTest`, indicating the file also protects crash recovery while still requiring later declarations to print.

## `sources/llvm-project/clang/test/Index/print-usrs.c`
Purpose: test textual USR generation for Objective-C entities using `c-index-test -print-usr-file`. The file is not real C syntax; it is a mini command language consumed by the test tool.

Important symbols/configuration: pseudo-entities `ObjCClass NSObject`, category `foo`, ivar `x`, methods `foo:` / `baz:with`, property `gimme`, protocol `blah`. Dependencies are libclang USR encoding for Objective-C classes/categories/ivars/methods/properties/protocols. Risk is low but API-facing: any USR format change would break downstream tools.

Study notes: this is one of the few files where the source is declarative test input rather than compilable language code.

## `sources/llvm-project/clang/test/Index/record-completion-invocation.c`
Purpose: ensure libclang emits a structured invocation record when code completion crashes or fails, including operation type, tool args, completion location, and unsaved-file hashes. The file itself is just a harness for remapped completion input.

Important symbols/configuration: `CINDEXTEST_INVOCATION_EMISSION_PATH`, `-code-completion-at=%s:10:1`, `-remap-file=...record-parsing-invocation-remap.c`, optional `LIBCLANG_DISABLE_CRASH_RECOVERY=1`, and JSON `CHECK`. Dependencies are libclang crash/failure logging infrastructure and unsaved-file hashing. Risk is environment/path sensitivity, but regexes keep it manageable.

Study notes: unlike parse logging, this test expects `"libclang.operation":"complete"` and an `"invocation-args"` array.

## `sources/llvm-project/clang/test/Index/record-parsing-invocation.c`
Purpose: verify analogous structured invocation recording for parse operations, including cleanup of the emitted file on successful parse and inclusion of unsaved-file hashes for remapped sources. The source deliberately crashes the parser unless `AVOID_CRASH` is defined.

Important symbols/configuration: `#pragma clang __debug parser_crash`, `CINDEXTEST_INVOCATION_EMISSION_PATH`, crash/no-crash runs, and remapped unsaved-file run checked via JSON. Dependencies are libclang parse invocation logging, crash recovery, and file cleanup behavior. Risk is test-environment dependence around temporary files and parser-crash support.

Study notes: this file distinguishes failed parse persistence from successful parse cleanup, which is more than simple logging correctness.

## `sources/llvm-project/clang/test/Index/recover-bad-code-rdar_7487294.c`
Purpose: regression test for parser recovery and memory management around erroneous VLAs, specifically avoiding a historical double-free when reclaiming the VLA size expression. The code deliberately references undeclared `help` after declaring `int y[x * 3];`.

Important symbols/configuration: plain `%clang_cc1 -fsyntax-only`, comment explaining no `--disable-free`, and expected undeclared-identifier diagnostic. Dependencies are compiler error recovery and AST lifetime management, not libclang indexing output. Risk is subtle: this test is about not crashing or double-freeing during teardown after a syntax error.

Study notes: the VLA size expression `x * 3` is the key stimulus; the visible diagnostic is only the externally observable symptom.
