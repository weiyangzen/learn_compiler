## `sources/llvm-project/clang/test/FixIt/fixit-cxx11-attributes.cpp`
Purpose: regression for C++11 attribute-placement fix-its. Symbols/config: `ClassSpecifier`, `BaseSpecifier`, `_Clang` scope suggestion, `// RUN:` with `-fixit` and parseable fixits. Deps/integration: `clang_cc1`, `FileCheck`, warning/error verifier. Risks/study: validates insertion/removal ranges around class/base-specifier grammar where duplicated fix-it anchors are easy to regress.

## `sources/llvm-project/clang/test/FixIt/fixit-cxx11-compat.cpp`
Purpose: checks C++98 `-Wc++11-compat` fix-it behavior for literal-suffix tokenization. Symbols/config: macros `bar`, `_bar`; `-Werror`, `-std=c++98`. Deps/integration: Clang lexer/diagnostic pipeline. Risks/study: adjacent string/macro spelling is lexically fragile and can break automatic edits.

## `sources/llvm-project/clang/test/FixIt/fixit-cxx1y-compat.cpp`
Purpose: tests C++14 compatibility warning that `constexpr` non-static members stop being implicitly `const`. Symbols/config: `struct S`, overloaded `f`; `-std=c++11` plus fixit recompile under C++11/C++1y. Deps/integration: semantic warning plus source rewrite. Risks/study: overloaded declaration pairing means the fix-it must target only the `constexpr` overload.

## `sources/llvm-project/clang/test/FixIt/fixit-deducing-this.cpp`
Purpose: verifies fix-its for explicit object parameters (“deducing this”) in C++2c. Symbols/config: `this S`, `foo.` insertion, `S::` qualification. Deps/integration: new parser/semantic paths for explicit object members. Risks/study: address-taking, unqualified calls, and member access all need different corrections.

## `sources/llvm-project/clang/test/FixIt/fixit-defaulted-comparison.cpp`
Purpose: ensures defaulted comparison operators missing `const` get fix-its in C++23. Symbols/config: `std::partial_ordering`, `operator<=>`, `operator==`. Deps/integration: comparison synthesis rules in Sema. Risks/study: insertion points differ for three-way vs equality operators.

## `sources/llvm-project/clang/test/FixIt/fixit-enum-scoped.cpp`
Purpose: exhaustive fix-it coverage for arithmetic/comparison/bitwise use of scoped enums. Symbols/config: `GH24265`, `E_int`, `E_long`, many binary and compound operators; Darwin triple. Deps/integration: operator diagnostics and cast suggestion machinery. Risks/study: cast type must match enum underlying type and operator-side placement must remain stable across many forms.

## `sources/llvm-project/clang/test/FixIt/fixit-eof-space.c`
Purpose: tests fix-it emission at EOF without newline and with trailing space. Symbols/config: duplicate `extern`; binary/noeol file comment. Deps/integration: parseable-fixit renderer near file end. Risks/study: classic off-by-one and newline-normalization edge case.

## `sources/llvm-project/clang/test/FixIt/fixit-errors-1.c`
Purpose: minimal fix-it smoke test for warning cleanup while preserving fatal EOF error. Symbols/config: backslash-newline string, expected `no newline at end of file`. Deps/integration: `-fixit` followed by pedantic recompilation. Risks/study: file intentionally stays broken at EOF, so automation must not “over-fix”.

## `sources/llvm-project/clang/test/FixIt/fixit-errors.c`
Purpose: broad C fix-it regression set for tag mismatch, function-call/member syntax, and misplaced `_Noreturn`. Symbols/config: `struct s` vs `union s`, `get_origin->x`, C11-gated `_Noreturn` tests. Deps/integration: parser, Sema, language-mode gating. Risks/study: mixes recoverable and unrecoverable diagnostics; fix-it applicability depends on standard version.

## `sources/llvm-project/clang/test/FixIt/fixit-function-call.cpp`
Purpose: checks non-applied note-level fix-its for `*`/`&` argument mismatches and related conversions. Symbols/config: overloads `f0/f1/m`, base/derived `A/B/C`, `accept_void`. Deps/integration: overload resolution diagnostics plus note fix-it text. Risks/study: many “do not suggest” cases guard against unsafe dereference/addressing or access-control mistakes.

## `sources/llvm-project/clang/test/FixIt/fixit-include.c`
Purpose: tests include-style correction from angled to quoted local header. Symbols/config: missing `<fixit-include.h>`, local copied header, unknown pragma. Deps/integration: header search diagnostics and fix-it printer. Risks/study: only include spelling should change; unrelated pragma warning proves file still parses.

## `sources/llvm-project/clang/test/FixIt/fixit-include.h`
Purpose: empty fixture header for include-style fix-it tests. Symbols/config: none. Deps/integration: consumed by `fixit-include.c`. Risks/study: emptiness isolates header-search behavior from semantic noise.

## `sources/llvm-project/clang/test/FixIt/fixit-large-file.cpp`
Purpose: regression for in-place fix-it on mmapped/large files, especially Windows. Symbols/config: `p.x` vs `p->x`, oversized comment block, copy-to-temp workflow. Deps/integration: file rewrite path under `-fixit`. Risks/study: validates Clang can rewrite mapped files without leaving residual errors.

## `sources/llvm-project/clang/test/FixIt/fixit-missing-type-spec.c`
Purpose: tests insertion of implicit `int` in old C modes and diagnostic differences in C90/C99/C23. Symbols/config: top-level and local declarations, attributes, `f2(void)`; multiple `verify` prefixes. Deps/integration: parser + standard-mode diagnostics + `cat %t | FileCheck`. Risks/study: C23 turns historical fix-it cases into hard errors, so behavior is intentionally mode-sensitive.

## `sources/llvm-project/clang/test/FixIt/fixit-newline-style.c`
Purpose: verifies caret/fix-it display on CRLF input. Symbols/config: unused label `ddd`, `-strict-whitespace`. Deps/integration: diagnostic renderer newline handling. Risks/study: ensures caret alignment is not broken by Windows line endings.

## `sources/llvm-project/clang/test/FixIt/fixit-nullability-declspec.cpp`
Purpose: tests moving nullability specifiers from pointee type onto pointer/function-pointer/block-pointer. Symbols/config: `_Nullable`, `_Nonnull`, `-fblocks`, `-Werror=nullability-declspec`. Deps/integration: attribute parsing in C++ with blocks enabled. Risks/study: similar spellings target different declarator shapes.

## `sources/llvm-project/clang/test/FixIt/fixit-pmem.cpp`
Purpose: intended fix-it test for pointer-to-member misuse (`p.*ps`, `s->*ps`). Symbols/config: `S`, member and member-function pointers; `XFAIL: *`. Deps/integration: disabled regression. Risks/study: currently documents unsupported/broken rewrite behavior rather than enforcing success.

## `sources/llvm-project/clang/test/FixIt/fixit-pragma-attribute.c`
Purpose: checks subject-set completion text for malformed `#pragma clang attribute push` in C mode. Symbols/config: `abi_tag("a")`, expected `apply_to = any(function, record(unless(is_union)), variable)`. Deps/integration: pragma parser and attribute subject matcher. Risks/study: language mode matters; C should not suggest C++-only subjects.

## `sources/llvm-project/clang/test/FixIt/fixit-pragma-attribute.cpp`
Purpose: extensive C++ pragma-attribute fix-it suite for missing wrappers, duplicated subjects, contradictions, and malformed `apply_to`. Symbols/config: many `#pragma clang attribute push` variants, `annotate`, `abi_tag`, `objc_externally_retained`, `[[noreturn]]`. Deps/integration: pragma parser, subject canonicalization, attribute syntax bridging. Risks/study: high combinatorial surface; many checks prevent over-suggesting for attributes without strict subject sets.

## `sources/llvm-project/clang/test/FixIt/fixit-pragma-pack.c`
Purpose: tests `#pragma pack()` fix-it to `pop` after a prior `push`. Symbols/config: `#pragma pack (push, 1)` then empty `#pragma pack()`. Deps/integration: pragma state tracking. Risks/study: tiny parser correction with stateful context.

## `sources/llvm-project/clang/test/FixIt/fixit-punctuator-spelling.cpp`
Purpose: verifies missing `:` after `case` gets a direct punctuator fix-it. Symbols/config: `switch`, `case 1`. Deps/integration: parser token expectation diagnostics. Risks/study: simplest spelling correction; useful as baseline for punctuator insertions.

## `sources/llvm-project/clang/test/FixIt/fixit-recompile-warning-options.cpp`
Purpose: ensures `-fixit-recompile` preserves warning-option state across recompilation. Symbols/config: C++14 `static_assert(true);`, `-Wno-deprecated-register`. Deps/integration: temporary rewrite + second compile. Risks/study: regression guards against recompile phase enabling unrelated warnings under newer language semantics.

## `sources/llvm-project/clang/test/FixIt/fixit-recompile.c`
Purpose: tests `-fixit-recompile` on C `_Complex` default-type insertion and interaction with `-fix-only-warnings`. Symbols/config: `_Complex cd;`. Deps/integration: preprocessor output checked after temporary rewrite. Risks/study: verifies warning-fix path works even when recompiling with `-E`.

## `sources/llvm-project/clang/test/FixIt/fixit-recursive-block.c`
Purpose: checks `__block` insertion suggestion for recursively captured block variables. Symbols/config: `arc_fail`, ARC vs non-ARC `verify`, Apple blocks triple. Deps/integration: capture analysis, ARC-specific diagnostic text. Risks/study: same source exercises two ownership modes with different wording but same fix.

## `sources/llvm-project/clang/test/FixIt/fixit-static-assert.cpp`
Purpose: tests C++14-to-C++17 static-assert message fix-its. Symbols/config: string-literal and no-message forms, raw strings, intentionally unsupported transformation comments. Deps/integration: semantic extension warning + fixit recompile. Risks/study: distinguishes safe syntactic rewrites from semantically trickier reordered expressions.

## `sources/llvm-project/clang/test/FixIt/fixit-suffix.c`
Purpose: verifies `-fixit=<suffix>` writes sidecar output preserving original extension chain. Symbols/config: `_Complex cd;`, temp file `.extrasuffix`. Deps/integration: output naming logic for rewritten files. Risks/study: file-name transformation, not language behavior, is under test.

## `sources/llvm-project/clang/test/FixIt/fixit-typedef-instead-of-typename-typo.cpp`
Purpose: typo-correction test suggesting `typename` inside template parameter list and speculative parse recovery afterward. Symbols/config: `template <typename A, typedef B>`, dependent `B member`. Deps/integration: parser typo recovery plus parseable fixit output. Risks/study: correction must unlock later parsing without cascading bogus type errors.

## `sources/llvm-project/clang/test/FixIt/fixit-unicode-named-escape-sequences.c`
Purpose: tests fix-it suggestions for invalid Unicode named escapes. Symbols/config: `\N{...}` cases covering spacing/case corrections and near-match suggestions. Deps/integration: Unicode name lookup and machine-readable fix-it escaping. Risks/study: exact replacement ranges and capitalization/hyphen normalization are easy to misrender.

## `sources/llvm-project/clang/test/FixIt/fixit-unicode-with-utf8-output.c`
Purpose: additional UTF-8-terminal rendering checks for diagnostics from `fixit-unicode.c`. Symbols/config: strict-whitespace checks around delta, Thai, and CJK text. Deps/integration: reuses sibling source via `%S/fixit-unicode.c`; requires `utf8-capable-terminal`. Risks/study: display alignment varies by terminal, so this file only checks visually meaningful subsets.

## `sources/llvm-project/clang/test/FixIt/fixit-unicode.c`
Purpose: platform-independent Unicode diagnostic/fix-it regression. Symbols/config: snowman identifier rejection, `%d` vs `1L`, undeclared identifiers with Thai/CJK names. Deps/integration: lexer, typo correction, format warning, machine-readable fixits. Risks/study: byte-based ranges and human-rendered columns diverge for multibyte characters.

## `sources/llvm-project/clang/test/FixIt/fixit-uninit.c`
Purpose: tests uninitialized-variable fix-its for `_Bool` with and without `false` macro availability. Symbols/config: macro-defined `bool/false/true`, three functions. Deps/integration: definite-uninitialized analysis. Risks/study: initializer text is context-sensitive (`0` vs `false`) based on macro environment.

## `sources/llvm-project/clang/test/FixIt/fixit-unknown-attributes.cpp`
Purpose: typo-correction suite for unknown C++11 and GNU attributes. Symbols/config: `gnu::deprecated`, `noreturn`, `address_spaci`, GNU `__attribute__` spelling. Deps/integration: attribute lookup and edit suggestions across bracketed and GNU syntaxes. Risks/study: namespace and attribute-name corrections can stack, so ranges must not collide.

## `sources/llvm-project/clang/test/FixIt/fixit-unrecoverable.c`
Purpose: documents typo suggestions in cases Clang still cannot recover from. Symbols/config: `unsinged`. Deps/integration: `-verify` only, no fixit application. Risks/study: tracks a gap between suggestion quality and parser recovery.

## `sources/llvm-project/clang/test/FixIt/fixit-unrecoverable.cpp`
Purpose: same unrecoverable-typo pattern for C++. Symbols/config: `static_cst`, `zoobar` vs `Foobar`/`Goobar`. Deps/integration: typo engine in templates and declarations. Risks/study: keeps hard failures visible even when suggestions exist.

## `sources/llvm-project/clang/test/FixIt/fixit-unused-lambda-capture-trailing-tokens.cpp`
Purpose: exhaustive rewrite test for removing unused lambda captures while preserving commas, comments, newlines, init-captures, and macros. Symbols/config: many `F*` lambdas, `MACRO_CAPTURE`, `M_A/M_B`, `POINTER` caret checks. Deps/integration: warning fixer for `-Wunused-lambda-capture`. Risks/study: token-range surgery is the core risk; macro boundaries intentionally limit or alter removals.

## `sources/llvm-project/clang/test/FixIt/fixit-unused-lambda-capture.cpp`
Purpose: smaller applied-fix test for unused lambda captures in normal syntax and `this`/`*this` cases. Symbols/config: captures by value/reference, init-captures, macros. Deps/integration: source rewrite under C++17. Risks/study: tests semantic distinction where `*this` must stay if `this` is used in body.

## `sources/llvm-project/clang/test/FixIt/fixit-vexing-parse-cxx0x.cpp`
Purpose: C++11 vexing-parse fix-it regression. Symbols/config: `X x();`, `Ptr p();`, `char16_t`, `char32_t`, initializer replacements using `{}`/`nullptr`/UTF literals. Deps/integration: parser ambiguity diagnostic. Risks/study: chosen default initializer depends on type category.

## `sources/llvm-project/clang/test/FixIt/fixit-vexing-parse.cpp`
Purpose: large C++98 vexing-parse suite with initializer insertion, paren removal, comma-to-semicolon repair, and redundant-parens diagnostics. Symbols/config: `S/T/U/V/W/X`, `F1/F2`, namespace `RedundantParens`. Deps/integration: parser ambiguity resolution and fix-it hints. Risks/study: type-dependent suggested initializers and multiple overlapping edits make this a high-value regression file.

## `sources/llvm-project/clang/test/FixIt/fixit.c`
Purpose: broad C fix-it corpus for pedantic/GNU-extension cleanups. Symbols/config: `_Complex`, designated initializers, implicit-int parameters, missing punctuation, tag-qualifier fixes, unused labels, accidental commas, missing semicolons, malformed `visibility`. Deps/integration: parser, Sema, warning-to-fixit pipeline. Risks/study: many independent rewrites in one file; useful for end-to-end “fix then compile cleanly” coverage.

## `sources/llvm-project/clang/test/FixIt/fixit.cpp`
Purpose: broad C++ fix-it corpus spanning qualifiers, templates, access declarations, typo correction, accidental operators, casts/addressing, destructor syntax, arrow-vs-dot, vexing punctuation, and zero-init. Symbols/config: many namespaces (`rdar*`, `greatergreater`, `dtor_fixit`, `arrow_suggest`, etc.). Deps/integration: parser/Sema diagnostic surface across C++98 and C++11. Risks/study: high churn area; many checks encode historical bugs and known bad fix-its in comments.

## `sources/llvm-project/clang/test/FixIt/format-darwin-enum-class.cpp`
Purpose: format-warning fix-its for Darwin typedef-backed `enum class` values passed to `printf`. Symbols/config: `CFIndex`, `NSInteger`, `NSUInteger`, LP64-dependent typedefs. Deps/integration: format checker plus cast insertion and format-specifier rewrite. Risks/study: target ABI changes the correct cast/format width.

## `sources/llvm-project/clang/test/FixIt/format.cpp`
Purpose: generic format fix-its for scoped enums and macro-wrapped `printf`. Symbols/config: `N::E`, `S::Type`, `FixedE : uint32_t`, `LOG(...)`. Deps/integration: format checker must see through macros and multiline argument layout. Risks/study: tests both format-string edits and argument casts, sometimes only one of them.

## `sources/llvm-project/clang/test/FixIt/member-mismatch.cpp`
Purpose: out-of-line member-definition mismatch fix-its for missing/extra `const`. Symbols/config: `Foo::get`, `Foo::set`. Deps/integration: declaration matching in C++ method definitions. Risks/study: tiny but important qualifier-range corrections.

## `sources/llvm-project/clang/test/FixIt/messages.cpp`
Purpose: renderer test for overlapping insertion hints. Symbols/config: aggregate `A var = { b };`. Deps/integration: textual diagnostic presentation, not machine fixits. Risks/study: overlapping insertions should still show intelligible helper text.

## `sources/llvm-project/clang/test/FixIt/no-diagnostics-fixit-info.c`
Purpose: checks `-fno-diagnostics-fixit-info` suppresses rendered fix-it snippets while keeping the diagnostic. Symbols/config: missing semicolon after `struct Foo`. Deps/integration: diagnostic printer flag behavior. Risks/study: ensures UI-only suppression does not affect error emission.

## `sources/llvm-project/clang/test/FixIt/no-fixit.cpp`
Purpose: negative test asserting certain diagnostics intentionally have no fix-it. Symbols/config: malformed template-template parameter, unqualified member address, deleted destructor via pointer. Deps/integration: parseable-fixits output must stay empty. Risks/study: guards against unsafe over-eager suggestions.

## `sources/llvm-project/clang/test/FixIt/no-macro-fixit.c`
Purpose: ensures warning notes in macro-expanded assignment-in-condition cases are not auto-applied. Symbols/config: `va_arg` macro, assignment inside `while`. Deps/integration: macro expansion + warning notes. Risks/study: macro-origin edits are intentionally avoided.

## `sources/llvm-project/clang/test/FixIt/no-typo.c`
Purpose: confirms `-fno-spell-checking` disables typo correction. Symbols/config: `Point` vs `point`. Deps/integration: diagnostic option gating. Risks/study: prevents hidden suggestions when spell-checking is off.

## `sources/llvm-project/clang/test/FixIt/typo-crash.cpp`
Purpose: crash regression for missing template name and tricky namespace typo correction. Symbols/config: `template_id2<>`, `PR12297::A/B::T`, out-of-line `A::global`. Deps/integration: typo engine + namespace qualification recovery. Risks/study: comments note current suggestion quality is imperfect but must not crash.

## `sources/llvm-project/clang/test/FixIt/typo-location-bugs.cpp`
Purpose: location-accuracy regression for typo suggestions in overload/default-arg and base-class scope cases. Symbols/config: `A::f`, `B::Foo`, `did you mean`. Deps/integration: typo correction anchored to call sites. Risks/study: wrong source ranges here would corrupt applied fixes.

## `sources/llvm-project/clang/test/FixIt/typo-using.cpp`
Purpose: typo-correction tests for `using` and `using typename` declarations across namespace/member/type/value cases. Symbols/config: multiple `using_suggestion_*` namespaces. Deps/integration: name lookup and diagnostic suggestion engine. Risks/study: distinguishes missing member vs dropped scope specifier suggestions.

## `sources/llvm-project/clang/test/FixIt/typo.c`
Purpose: C typo-correction and tag-qualification fix-it coverage. Symbols/config: designated initializers `bunds`/`topleft`, `Rectangle` tag, `rectangle` typedef typo, `unsinged`. Deps/integration: C lookup and field-designator diagnostics. Risks/study: mixed initializer and type-name corrections stress range accuracy.

## `sources/llvm-project/clang/test/FixIt/unevaluated-strings.cpp`
Purpose: C++2c fix-its removing encoding prefixes from unevaluated string literals in `static_assert`. Symbols/config: `L`, `u8`, `u`, `U` forms. Deps/integration: new standard rule enforcement. Risks/study: edit is deletion-only but prefix lengths differ.

## `sources/llvm-project/clang/test/Format/access-modifiers.cpp`
Purpose: clang-format regression for `EmptyLineBeforeAccessModifier` modes. Symbols/config: `LogicalBlock` then `Never`, structs `foo1/bar1/foo2/bar2/foo3/bar3`. Deps/integration: `clang-format` line-range formatting. Risks/study: access-modifier blank-line policy is style-sensitive and easy to regress.

## `sources/llvm-project/clang/test/Format/adjust-indent.cpp`
Purpose: checks partial-range formatting reindents surrounding code correctly. Symbols/config: one misformatted function, `-lines=2:2`. Deps/integration: clang-format incremental formatting. Risks/study: range formatting must preserve context indentation.

## `sources/llvm-project/clang/test/Format/basic.cpp`
Purpose: basic clang-format normalization smoke test. Symbols/config: `int *i;` pointer-spacing. Deps/integration: default LLVM style formatting. Risks/study: baseline sanity for test harness.

## `sources/llvm-project/clang/test/Format/clang-format-ignore.cpp`
Purpose: end-to-end tests for `.clang-format-ignore` semantics, negation, nesting, globbing, stdin handling, and verbose output. Symbols/config: temporary dirs/files, multiple `CHECK` prefixes. Deps/integration: command-line tool behavior and path matching. Risks/study: ignore precedence and directory-scoped overrides are the main edge cases.

## `sources/llvm-project/clang/test/Format/cursor.cpp`
Purpose: tests JSON cursor remapping from original to formatted text. Symbols/config: `-cursor=6`, expected `"Cursor": 3`. Deps/integration: clang-format cursor reporting API. Risks/study: consumers depend on exact post-format cursor positions.

## `sources/llvm-project/clang/test/Format/disable-format.cpp`
Purpose: checks `-style=none` leaves input untouched. Symbols/config: one intentionally misformatted declaration. Deps/integration: style parser and no-op mode. Risks/study: important guard against unintended formatting when disabled.

## `sources/llvm-project/clang/test/Format/disable-include-sorting.cpp`
Purpose: verifies include sorting can be disabled via style or CLI. Symbols/config: `<b>` before `<a>`, `SortIncludes: false`, `-sort-includes=false`. Deps/integration: include-sorting subsystem. Risks/study: CLI/style precedence matters.

## `sources/llvm-project/clang/test/Format/dry-run-alias.cpp`
Purpose: confirms `-n` alias warns instead of editing. Symbols/config: `-i -n`, stderr grep for “code should be clang-formatted”. Deps/integration: dry-run diagnostics. Risks/study: command-line aliases should stay equivalent.

## `sources/llvm-project/clang/test/Format/dry-run-warning.cpp`
Purpose: tests dry-run warning emission differences for filename input vs stdin and already-formatted vs unformatted JSON. Symbols/config: generated `%t.json`, `CHECK2` warning only in file-path mode. Deps/integration: format/no-format detection and reporting. Risks/study: stdin lacks filename context, so warning policy differs.

## `sources/llvm-project/clang/test/Format/dry-run.cpp`
Purpose: same dry-run warning test using `--dry-run` spelling. Symbols/config: `-i --dry-run`. Deps/integration: option alias parity. Risks/study: command synonyms must match behavior.

## `sources/llvm-project/clang/test/Format/dump-config-cxx.h`
Purpose: verifies language detection for config dumping on C++ headers. Symbols/config: `clang-format -dump-config`, expected `Language: Cpp`. Deps/integration: filename/language inference. Risks/study: header classification matters for style defaults.

## `sources/llvm-project/clang/test/Format/dump-config-list-override.cpp`
Purpose: documents current list-override behavior in dumped config, especially `ForEachMacros`. Symbols/config: default vs override vs longer override lists, comment notes current behavior is confusing. Deps/integration: YAML config merge semantics. Risks/study: this is partly a spec-by-test for existing, arguably wrong behavior.

## `sources/llvm-project/clang/test/Format/dump-config-objc-macros.h`
Purpose: checks `-dump-config` classifies Objective-C macro-heavy headers as ObjC. Symbols/config: `NS_ASSUME_NONNULL_BEGIN/END`, `FOUNDATION_EXTERN`. Deps/integration: language detection heuristics. Risks/study: Objective-C headers often lack `@interface`, so macro cues matter.

## `sources/llvm-project/clang/test/Format/dump-config-objc.h`
Purpose: simple ObjC language-detection dump test. Symbols/config: `@interface Foo`. Deps/integration: clang-format language inference. Risks/study: baseline ObjC classification.

## `sources/llvm-project/clang/test/Format/error-config.cpp`
Purpose: tests warning-vs-error handling for unknown style keys. Symbols/config: `UnknownKey`, `--Wno-error=unknown`. Deps/integration: config parser diagnostics. Risks/study: users depend on downgrade path for forward/backward compatibility.

## `sources/llvm-project/clang/test/Format/error-unfound-files.cpp`
Purpose: ensures clang-format reports multiple missing input files. Symbols/config: nonexistent `a.c`, `b.c`. Deps/integration: CLI error aggregation. Risks/study: both filenames should surface, not just first failure.

## `sources/llvm-project/clang/test/Format/fail-on-incomplete.cpp`
Purpose: checks `-fail-on-incomplete-format` exits nonzero on syntactically incomplete input. Symbols/config: `int a(`. Deps/integration: parser recovery and tool exit status. Risks/study: distinguishes partial formatting from accepted-but-incomplete input.

## `sources/llvm-project/clang/test/Format/incomplete.cpp`
Purpose: verifies incomplete-format JSON metadata and partial formatting. Symbols/config: `"IncompleteFormat": true`, bad line `f  ( g  (;`. Deps/integration: structured clang-format output. Risks/study: consumers can detect incomplete formatting programmatically.

## `sources/llvm-project/clang/test/Format/inplace.cpp`
Purpose: Windows regression for in-place formatting of large mapped files without leftover temp files. Symbols/config: giant file body, `RF*.TMP` negative check. Deps/integration: filesystem rewrite path. Risks/study: temporary-file cleanup under mapping pressure.

## `sources/llvm-project/clang/test/Format/language-detection.cpp`
Purpose: tests `-assume-filename` changes tokenization/formatting rules by language. Symbols/config: `a >>>= b;`, JS vs C++. Deps/integration: lexer mode selection. Risks/study: identical text formats differently by language.

## `sources/llvm-project/clang/test/Format/line-ranges.cpp`
Purpose: checks multiple `-lines` ranges and validates bad range diagnostics. Symbols/config: three pointer lines plus invalid `0:1` and `2:1`. Deps/integration: range parser and partial formatter. Risks/study: line-number validation must fail early and clearly.

## `sources/llvm-project/clang/test/Format/list-ignored.cpp`
Purpose: tests `-list-ignored` output under ignore files, negation, nesting, and defaults. Symbols/config: temporary tree mirroring ignore tests. Deps/integration: ignore matcher distinct from formatter execution. Risks/study: listing ignored files must follow same precedence rules as formatting.

## `sources/llvm-project/clang/test/Format/lit.local.cfg`
Purpose: local lit configuration for clang-format tests. Symbols/config: supported suffix list, AIX `ShTest` override, creation of empty `.clang-format-ignore`. Deps/integration: test harness setup. Risks/study: the empty ignore file deliberately isolates tests from parent-directory configs.

## `sources/llvm-project/clang/test/Format/multiple-inputs-error.cpp`
Purpose: verifies `-offset/-length/-lines` are rejected with multiple files. Symbols/config: copied `%t-1.cpp/%t-2.cpp`. Deps/integration: CLI argument validation. Risks/study: single-file-only options must not silently apply to first input.

## `sources/llvm-project/clang/test/Format/multiple-inputs-inplace.cpp`
Purpose: checks `-i` formats multiple files in place. Symbols/config: two copied inputs, same pointer-spacing expectation. Deps/integration: multi-file rewrite loop. Risks/study: output consistency across files.

## `sources/llvm-project/clang/test/Format/multiple-inputs.cpp`
Purpose: stdout formatting test for multiple inputs. Symbols/config: two copies, two repeated checks. Deps/integration: sequential multi-file output. Risks/study: no dropped or merged outputs.

## `sources/llvm-project/clang/test/Format/ranges.cpp`
Purpose: tests byte-offset based formatting ranges. Symbols/config: two `-offset/-length` pairs across three lines. Deps/integration: offset-range parser. Risks/study: offset math differs from line-range math and is easy to regress.

## `sources/llvm-project/clang/test/Format/remove-duplicate-includes.cpp`
Purpose: checks include sorting/dedup only within selected lines while leaving code formatting elsewhere. Symbols/config: duplicated `<a>/<b>` includes, `SortIncludes: true`. Deps/integration: include cleaner plus normal formatter. Risks/study: duplicate removal must preserve surrounding non-include content.

## `sources/llvm-project/clang/test/Format/style-on-command-line.cpp`
Purpose: large matrix for style YAML parsing, fallback-style behavior, file-based config discovery, pointer-binding options, empty configs, and Windows caveat. Symbols/config: many `CHECK` prefixes, temp `.clang-format`/`_clang-format`. Deps/integration: config parser and style inheritance. Risks/study: key precedence and invalid-config diagnostics are the focus.

## `sources/llvm-project/clang/test/Format/verbose.cpp`
Purpose: verifies `-verbose` only emits formatting progress when requested. Symbols/config: stderr greps with and without flag. Deps/integration: tool logging path. Risks/study: keeps default CLI quiet.

## `sources/llvm-project/clang/test/Format/xmloutput.cpp`
Purpose: tests XML replacement output including include sorting and code spacing fixes. Symbols/config: `-output-replacements-xml`, `<replacements incomplete_format='false'>`. Deps/integration: editor/tooling integration format. Risks/study: serialized replacement text must preserve escaping and ordering.

## `sources/llvm-project/clang/test/Frontend/Inputs/NextIncludes/rewrite-includes9.h`
Purpose: second-level include-next fixture. Symbols/config: `included_line9`. Deps/integration: consumed by `rewrite-includes9.h` sibling test input. Risks/study: trivial payload isolates include-next expansion.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/libs/boost/all.h`
Purpose: fixture header including `warn.h` from `boost` subtree. Symbols/config: plain include. Deps/integration: used by system-header-prefix tests. Risks/study: path prefix, not content, is what matters.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/libs/boost/warn.h`
Purpose: warning-trigger fixture for `BOOST` macro. Symbols/config: `#if BOOST`. Deps/integration: included through system-header-prefix tests to observe warning suppression/classification. Risks/study: macro guard intentionally provokes undefined-macro warning behavior.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/libs/mylib/all.h`
Purpose: fixture header including `warn.h` from `mylib`. Symbols/config: plain include. Deps/integration: paired with boost variant for prefix matching. Risks/study: distinguishes multiple library prefixes.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/libs/mylib/warn.h`
Purpose: warning-trigger fixture for `MYLIB`. Symbols/config: `#if MYLIB`. Deps/integration: same prefix-classification harness. Risks/study: content is minimal by design.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/line-directive-in-system.h`
Purpose: system-header-prefix fixture with `#line` remapping. Symbols/config: `#line 1 "foo.h"`, `foo(void);`. Deps/integration: tests how remapped filenames interact with system-header suppression. Risks/study: line directives can confuse header classification.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/noline.h`
Purpose: plain no-`#line` comparison fixture. Symbols/config: `foo(void);`. Deps/integration: paired with line-directive version. Risks/study: isolates effect of source remapping.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/src/all.h`
Purpose: aggregate include fixture spanning boost, mylib, and local `src` headers. Symbols/config: five includes. Deps/integration: drives prefix-specific warning behavior. Risks/study: mixed-system/user include graph.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/src/warn.h`
Purpose: local warning-trigger fixture. Symbols/config: `#if SRC`. Deps/integration: contrast against library-prefixed headers. Risks/study: used to verify only intended prefixes are treated as system-like.

## `sources/llvm-project/clang/test/Frontend/Inputs/SystemHeaderPrefix/with-header-guard.h`
Purpose: header-guard fixture for system-header-prefix and dependency tests. Symbols/config: `HEADER_GUARD`. Deps/integration: included repeatedly to verify dedup/suppression behavior. Risks/study: minimal content avoids unrelated diagnostics.

## `sources/llvm-project/clang/test/Frontend/Inputs/TestFramework.framework/Headers/TestFramework.h`
Purpose: framework-header fixture. Symbols/config: `static int f0(void) {}`. Deps/integration: probably exercises framework include handling. Risks/study: intentionally tiny; the framework path is the key signal.

## `sources/llvm-project/clang/test/Frontend/Inputs/absolute-paths.h`
Purpose: fixture that triggers missing-return warning. Symbols/config: `int f(void)` without return. Deps/integration: included by `absolute-paths.c` to test path rendering. Risks/study: warning source must be attributed to included file.

## `sources/llvm-project/clang/test/Frontend/Inputs/dashE/dashE.h`
Purpose: fixture for `-E -fkeep-system-includes` behavior. Symbols/config: `dashE_1`, include `<a.h>`, `dashE_2`. Deps/integration: used by `dashE-sysincludes.cpp`. Risks/study: mixes local body with system include passthrough.

## `sources/llvm-project/clang/test/Frontend/Inputs/dashE/sys/a.h`
Purpose: nested system-include fixture. Symbols/config: `a_1`, include `<b.h>`, `a_2`. Deps/integration: system include chain for preprocessing tests. Risks/study: ensures transitive system includes stay unexpanded when requested.

## `sources/llvm-project/clang/test/Frontend/Inputs/dashE/sys/b.h`
Purpose: leaf system-include fixture. Symbols/config: `b_1`. Deps/integration: included via `a.h`. Risks/study: simple sentinel content.

## `sources/llvm-project/clang/test/Frontend/Inputs/empty.h`
Purpose: empty include fixture. Symbols/config: none. Deps/integration: used in dependency-generation tests. Risks/study: isolates include bookkeeping from content.

## `sources/llvm-project/clang/test/Frontend/Inputs/line-directive.h`
Purpose: line-remapped warning fixture. Symbols/config: `#line 10 "foo.h"`, `foo(void);`. Deps/integration: tests whether system-header treatment follows remapped filename. Risks/study: similar to system-header-prefix remap case.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes-bom.h`
Purpose: BOM-handling fixture for rewrite-includes tests. Symbols/config: UTF-8 BOM plus comment. Deps/integration: preprocessor include rewriting. Risks/study: BOM preservation/consumption bugs are common.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes-messages.h`
Purpose: warning-producing include for rewrite-includes message tests. Symbols/config: `unused_variable` inside `f`. Deps/integration: lets rewritten includes still emit diagnostics. Risks/study: ensures diagnostics survive include rewriting.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes1.h`
Purpose: system-header and nested-include fixture. Symbols/config: `#pragma clang system_header`, `included_line1`, include `rewrite-includes2.h`. Deps/integration: rewrite-includes tests. Risks/study: system-header marking must be preserved.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes2.h`
Purpose: leaf include fixture. Symbols/config: `included_line2`. Deps/integration: pulled in by `rewrite-includes1.h`. Risks/study: simple expansion marker.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes3.h`
Purpose: warning-producing include fixture. Symbols/config: `unsigned int included_line3 = -10;`. Deps/integration: rewrite-includes warning behavior. Risks/study: implicit conversion warning source tracking.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes4.h`
Purpose: simple include fixture. Symbols/config: `included_line4`. Deps/integration: rewrite-includes tests. Risks/study: marker only.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes5.h`
Purpose: simple include fixture. Symbols/config: `included_line5`. Deps/integration: rewrite-includes tests. Risks/study: marker only.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes6.h`
Purpose: `#pragma once` fixture for rewrite-includes. Symbols/config: `included_line6`. Deps/integration: tests pragma-once handling during include rewriting. Risks/study: must avoid duplicate expansion.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes7.h`
Purpose: traditional include-guard fixture for rewrite-includes. Symbols/config: `REWRITE_INCLUDES_7`, `included_line7`. Deps/integration: comparison to `#pragma once`. Risks/study: guard recognition under rewriting.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes8.h`
Purpose: `__has_include`/`__has_include_next` fixture. Symbols/config: checks for present/absent headers. Deps/integration: preprocessor feature tests under include rewriting. Risks/study: conditional include queries must be preserved semantically.

## `sources/llvm-project/clang/test/Frontend/Inputs/rewrite-includes9.h`
Purpose: `include_next` fixture. Symbols/config: `__has_include_next` then `#include_next`. Deps/integration: pairs with `NextIncludes/rewrite-includes9.h`. Risks/study: next-include resolution is path-order sensitive.

## `sources/llvm-project/clang/test/Frontend/Inputs/test.h`
Purpose: duplicate-include fixture with header guard. Symbols/config: includes `test2.h` twice. Deps/integration: frontend include/dependency tests. Risks/study: verifies guard-based dedup.

## `sources/llvm-project/clang/test/Frontend/Inputs/test2.h`
Purpose: guarded payload header. Symbols/config: `int x;`. Deps/integration: included via `test.h`. Risks/study: sentinel for duplicate suppression.

## `sources/llvm-project/clang/test/Frontend/Inputs/test3.h`
Purpose: unguarded simple fixture. Symbols/config: `int y;`. Deps/integration: likely used where duplicate inclusion is desired. Risks/study: no guard by design.

## `sources/llvm-project/clang/test/Frontend/Weverything.c`
Purpose: regression that `-pedantic-errors` does not upgrade unrelated `-Weverything` warnings. Symbols/config: signed/unsigned compare in `f0`. Deps/integration: diagnostic severity layering. Risks/study: warning-group interactions can silently change build behavior.

## `sources/llvm-project/clang/test/Frontend/Wno-everything.c`
Purpose: ensures `-Wno-everything` still allows later re-enabled warnings like `-Wsign-compare`. Symbols/config: assignment in `if` plus sign compare. Deps/integration: warning option precedence. Risks/study: order of warning flags matters.

## `sources/llvm-project/clang/test/Frontend/aarch64-ignore-branch-protection-attribute.c`
Purpose: tests AArch64 target-attribute parsing for unsupported/supported branch-protection strings on a custom `pauthtest` target. Symbols/config: functions `f1`..`f5`, `branch-protection=*`, negative checks for emitted LLVM attrs. Deps/integration: frontend target attr parsing and IR attribute emission. Risks/study: unsupported suboptions must warn and drop attrs without failing compilation.

## `sources/llvm-project/clang/test/Frontend/aarch64-print-enabled-extensions-cc1.c`
Purpose: explores `-print-enabled-extensions` behavior under conflicting `-target-feature` toggles. Symbols/config: many RUN matrices, `FEAT_*` tables, `__ARM_FEATURE_SVE2`, inline asm requiring SVE2. Deps/integration: target feature resolution, driver vs cc1 differences, parser/MC mismatch. Risks/study: file explicitly documents current inconsistency between printed features, frontend semantics, and assembly acceptance.

## `sources/llvm-project/clang/test/Frontend/aarch64-target-cpu.c`
Purpose: smoke test for accepted AArch64 CPU names. Symbols/config: many `-target-cpu` RUN lines, `expected-no-diagnostics`. Deps/integration: target CPU name table. Risks/study: catches accidental removal/renaming of supported CPUs.

## `sources/llvm-project/clang/test/Frontend/aarch64-vscale-min.c`
Purpose: checks invalid `-mvscale-min=0` is rejected. Symbols/config: `+sve` feature, expected error text. Deps/integration: target-option validation. Risks/study: guards unsigned-range validation for vector-scale options.

## `sources/llvm-project/clang/test/Frontend/absolute-paths-import.h`
Purpose: included warning fixture for absolute-path diagnostics. Symbols/config: `#warning abc`. Deps/integration: consumed by `absolute-paths.c`. Risks/study: simple include note source.

## `sources/llvm-project/clang/test/Frontend/absolute-paths-symlinks.c`
Purpose: verifies `-fdiagnostics-absolute-paths` resolves symlinked source filenames. Symbols/config: generated `link.c -> test.c`, invalid token text. Deps/integration: diagnostic path canonicalization. Risks/study: symlink resolution is platform-sensitive; unsupported on Windows.

## `sources/llvm-project/clang/test/Frontend/absolute-paths.c`
Purpose: tests absolute-vs-relative path rendering for includes and line directives. Symbols/config: includes `absolute-paths-import.h` and `absolute-paths.h`, synthetic `#line 123 "non-existant.c"`. Deps/integration: diagnostic path formatting. Risks/study: existing-but-included files and fake filenames should be treated differently.

## `sources/llvm-project/clang/test/Frontend/aix-unsupported.c`
Purpose: ensures unsupported AIX struct-return flags are rejected on 32/64-bit PowerPC AIX triples. Symbols/config: `-maix-struct-return`, `-msvr4-struct-return`. Deps/integration: driver/cc1 option validation. Risks/study: target-specific unsupported-option handling.

## `sources/llvm-project/clang/test/Frontend/arm-branch-protection-default-arch.c`
Purpose: checks ARM default arch rejects all branch-protection target attributes. Symbols/config: `f1`..`f4` with `bti`/`pac-ret` combos; negative IR attribute checks. Deps/integration: target attribute parsing on ARM. Risks/study: all variants should warn uniformly and emit no function attrs.

## `sources/llvm-project/clang/test/Frontend/arm-branch-protection-lto.c`
Purpose: verifies branch-protection LLVM function attrs survive normal, LTO, and ThinLTO codegen. Symbols/config: `foo`, check prefixes `SIGN/BTE/ALL`. Deps/integration: frontend option lowering to IR attrs. Risks/study: LTO pipelines can accidentally drop module/function attributes.

## `sources/llvm-project/clang/test/Frontend/arm-ignore-branch-protection-option.c`
Purpose: tests warning when global branch-protection option is ignored for a function retargeted to unsupported `cortex-m0`. Symbols/config: target attr `arch=cortex-m0`, module-level attr still expected. Deps/integration: interaction between TU-wide options and per-function target attrs. Risks/study: function attrs should be suppressed while module metadata remains.

## `sources/llvm-project/clang/test/Frontend/arm-invalid-branch-protection.c`
Purpose: validates warning for invalid `b-key` branch-protection component on ARM. Symbols/config: several `-mbranch-protection=` combinations. Deps/integration: option parser. Risks/study: component validation must catch bad tokens inside compound strings.

## `sources/llvm-project/clang/test/Frontend/ast-codegen.c`
Purpose: ensures `.ast` output can round-trip into LLVM IR preserving asm, globals, and functions. Symbols/config: `__asm__("foo")`, `g0`, `f0`. Deps/integration: AST serialization/deserialization and codegen. Risks/study: AST files are ABI-like compiler artifacts; round-trip fidelity matters.

## `sources/llvm-project/clang/test/Frontend/ast-main.c`
Purpose: compares IR from source vs emitted AST for a simple C main. Symbols/config: `SDKROOT="/"`, `grep -v DIFile`, `diff`. Deps/integration: AST round-trip without debug-path noise. Risks/study: output equivalence is exact except for stripped debug file metadata.

## `sources/llvm-project/clang/test/Frontend/ast-main.cpp`
Purpose: same AST round-trip check for C++ templates and warning-bearing function body. Symbols/config: `S<T>::mf()` missing return, `fno-delayed-template-parsing`. Deps/integration: C++ AST serialization/codegen parity. Risks/study: templates and instantiated calls make this more realistic than the C version.

## `sources/llvm-project/clang/test/Frontend/backend-attribute-error-warning-optimize.c`
Purpose: tests backend-triggered `error` attribute diagnostics under optimization, including cleanup attribute use. Symbols/config: `foo`, `bar`, `cleaner_function`, `gnu::cleanup`, `x()` folding. Deps/integration: optimizer/codegen path, not just Sema. Risks/study: indirect-call case remains unsupported and documented.

## `sources/llvm-project/clang/test/Frontend/backend-attribute-error-warning.c`
Purpose: tests `error`/`warning` function attributes in C codegen-only mode and duplicate-attribute warnings. Symbols/config: `foo`, `bar`, `quux`, `__compiletime_assert_455`, duplicate attributes. Deps/integration: backend diagnostic emission plus warning suppression flag. Risks/study: message selection for duplicate attrs should use latest spelling.

## `sources/llvm-project/clang/test/Frontend/backend-attribute-error-warning.cpp`
Purpose: C++ variant of backend error/warning attribute tests including demangled names, templates, and conversion operators. Symbols/config: `nocall<int>`, `Widget::operator int()`. Deps/integration: backend diagnostics with C++ demangling. Risks/study: user-facing messages must show readable C++ signatures.

## `sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-cross-tu.c`
Purpose: tests inlining-chain diagnostics across header/source boundaries for warning/error attributes. Symbols/config: split-file `overflow.h` and `main.c`, `check_write/read/both`, `-fdiagnostics-show-inlining-chain`. Deps/integration: optimizer inlining plus diagnostic chain reconstruction. Risks/study: without debug info, fallback note should guide users toward `-gline-directives-only`.

## `sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-debug-vs-heuristic.cpp`
Purpose: compares heuristic vs debug-info-based inlining-chain location reporting. Symbols/config: `dangerous`, anonymous namespace helpers, `always_inline_wrapper`. Deps/integration: backend diagnostics choosing between srcloc heuristics and DILocation. Risks/study: line attribution should improve with debug info and remain coherent without it.

## `sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-modes.c`
Purpose: mode matrix for `-fdiagnostics-show-inlining-chain` disabled, heuristic, and debug variants. Symbols/config: `bad_func`, `level1/2`, `entry`. Deps/integration: backend warning rendering. Risks/study: ensures no extra notes when disabled and accurate/suggestive notes when enabled.

## `sources/llvm-project/clang/test/Frontend/backend-attribute-inlining.c`
Purpose: broad inlining-chain diagnostics suite covering warning/error attrs, deep nesting, multiple call sites, mixed depths, and incidental inlining. Symbols/config: many wrappers like `deep1..5`, `multi_wrapper`, `mixed_inner`. Deps/integration: optimizer + diagnostic chain walker. Risks/study: locationless “incidental” inline note is intentionally distinct from tracked inline sites.

## `sources/llvm-project/clang/test/Frontend/backend-diagnostic.c`
Purpose: exercises backend warning promotion/ignoring and inline-asm hard errors. Symbols/config: `-fwarn-stack-size=0`, `-Werror=frame-larger-than`, `stackSizeWarning`, register-heavy asm. Deps/integration: backend diagnostic severity mapping. Risks/study: backend warnings must obey frontend warning flags like normal diagnostics.

## `sources/llvm-project/clang/test/Frontend/cc1-return-codes.c`
Purpose: verifies informational cc1 flags return success. Symbols/config: `-help`, `-version`. Deps/integration: driver/cc1 process exit codes. Risks/study: tooling scripts rely on zero exit for info-only invocations.

## `sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute-n3037.c`
Purpose: tests C23/N3037 impact on `cfi_unchecked_callee`-decorated function pointer members and struct redefinition rules. Symbols/config: macro `CFI_UNCHECKED_CALLEE`, repeated `field_attr_test`, `func_t`. Deps/integration: attribute-bearing function type equivalence under changing C standard rules. Risks/study: same spelling is accepted differently before and after C23.

## `sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute.c`
Purpose: C semantic tests for `cfi_unchecked_callee` usage, decay, casts, comparisons, improper targets, and argumentless attribute syntax. Symbols/config: checked/unchecked pointers and typedefs. Deps/integration: type system and attribute propagation. Risks/study: warnings should appear only on implicit attribute-dropping conversions, not explicit casts or comparisons.

## `sources/llvm-project/clang/test/Frontend/cfi-unchecked-callee-attribute.cpp`
Purpose: comprehensive C++ coverage for `cfi_unchecked_callee` on functions, refs, member pointers, aliases, lambdas, explicit object members, and bracket syntax. Symbols/config: many typedef/using aliases, templates, lambdas, `MemberFunctionPointer()`. Deps/integration: C++ type system with attribute-qualified function types. Risks/study: this is effectively spec coverage for how the attribute participates in overloads, alias identity, and implicit conversions.

## `sources/llvm-project/clang/test/Frontend/check-sycl-device-target.cpp`
Purpose: validates allowed triples for `-fsycl-is-device`. Symbols/config: invalid `x86_64-unknown-unknown`, valid `spirv64-unknown-unknown` and default checks. Deps/integration: SYCL frontend target validation. Risks/study: device compilation must reject host triples early.

## `sources/llvm-project/clang/test/Frontend/cir-not-built.c`
Purpose: ensures `-emit-cir` gives a clean error when Clang lacks CIR support. Symbols/config: `UNSUPPORTED: cir-support`. Deps/integration: feature-gated frontend mode check. Risks/study: negative capability path should not crash.

## `sources/llvm-project/clang/test/Frontend/clang-abi-compat.cpp`
Purpose: validates accepted and rejected values for `-fclang-abi-compat`. Symbols/config: invalid strings/versions and valid `3.0`, `3.9`, `4`, `4.0`, `latest`. Deps/integration: option parser. Risks/study: strict value parsing prevents silently wrong ABI-selection behavior.

## `sources/llvm-project/clang/test/Frontend/compiler-options-dump.cpp`
Purpose: checks `-compiler-options-dump` reports language features and extensions by standard mode. Symbols/config: `CXX03`, `CXX17`, `C99` expectations. Deps/integration: frontend option/feature introspection JSON. Risks/study: feature-vs-extension booleans are easy to drift.

## `sources/llvm-project/clang/test/Frontend/cpp-output.c`
Purpose: tests comment preservation differences between `-E -C` and `-E -CC`. Symbols/config: macro `B x // comment`, `A(foo, bar)`. Deps/integration: preprocessor output rendering. Risks/study: macro-expanded comments are handled differently depending on comment-preservation mode.

## `sources/llvm-project/clang/test/Frontend/crash-diagnostic-renderer.cpp`
Purpose: crash regression for complex diagnostic rendering around malformed pseudo-destructor syntax. Symbols/config: broken `volatile long a ( a .~b`. Deps/integration: renderer with multiple overlapping errors/notes on one line. Risks/study: must not assert while printing stacked diagnostics.

## `sources/llvm-project/clang/test/Frontend/custom-diag-werror-interaction.c`
Purpose: ensures custom MC/DC coverage warning can be downgraded under `-Werror` via `-Wno-error=pgo-coverage`. Symbols/config: `-fprofile-instrument=clang -fcoverage-mcdc`, boolean expression with 3 conditions. Deps/integration: coverage instrumentation diagnostics. Risks/study: custom diagnostic groups must obey generic warning controls.

## `sources/llvm-project/clang/test/Frontend/darwin-eabi.c`
Purpose: verifies Darwin bare-metal ARM triples do not define hosted OS version macros. Symbols/config: multiple arm/thumb Apple triples, `CHECK-NOT` for iPhone/macOS version macros. Deps/integration: target macro predefinition. Risks/study: target-env classification influences many downstream conditionals.

## `sources/llvm-project/clang/test/Frontend/darwin-version.c`
Purpose: extensive checks for Darwin deployment-target version macros across iOS/macOS/tvOS/watchOS/DriverKit and extreme version values. Symbols/config: `__ENVIRONMENT_*_VERSION_MIN_REQUIRED__`, `__ENVIRONMENT_OS_VERSION_MIN_REQUIRED__`. Deps/integration: target triple parsing and predefines. Risks/study: version encoding rules differ by platform family and legacy macOS format.

## `sources/llvm-project/clang/test/Frontend/dashE-sysincludes.cpp`
Purpose: tests `-E -fkeep-system-includes` keeps system includes textual while expanding user includes. Symbols/config: local `dashE.h`, system `<a.h>`. Deps/integration: preprocessor include categorization. Risks/study: hybrid expansion/preservation semantics are easy to invert.

## `sources/llvm-project/clang/test/Frontend/dependency-gen-escaping.c`
Purpose: checks makefile dependency escaping for spaces, `$`, `#`, backslashes, and NMake mode. Symbols/config: awkward include names like `"    .h"` and `"a\b\#c\ d.h"`. Deps/integration: dependency file emitter. Risks/study: escaping rules differ between GNU make and NMake and are platform-sensitive.

## `sources/llvm-project/clang/test/Frontend/dependency-gen-has-include.c`
Purpose: verifies dependency generation includes headers found via `__has_include`/`__has_include_next` and excludes missing ones/system ones in `-MMD`. Symbols/config: temp header tree, `next-header.h`. Deps/integration: preprocessor queries feeding depfile generation. Risks/study: feature-test includes must participate in deps even without direct `#include`.

## `sources/llvm-project/clang/test/Frontend/dependency-gen-phony.c`
Purpose: tests `-MP` phony target emission for extra depfile entries, stdin input, and Darwin SDK noise. Symbols/config: `-Xclang -fdepfile-entry=...`, `Inputs/empty.h`. Deps/integration: dependency emitter. Risks/study: phony targets should be emitted for dependencies, not the source target itself.

## `sources/llvm-project/clang/test/Frontend/dependency-gen-symlink.c`
Purpose: ensures depfiles preserve both original and symlinked include paths while excluding system headers. Symbols/config: `a/header.h`, symlink `b/header.h`, system `with-header-guard.h`. Deps/integration: include tracking and canonicalization policy. Risks/study: symlink dedup must not erase distinct textual dependencies.

## `sources/llvm-project/clang/test/Frontend/dependency-gen-windows-duplicates.c`
Purpose: Windows-only regression preventing duplicate depfile entries differing only by case/separators. Symbols/config: includes `SubDir/X.h`, `subdir/x.h`, `<x.h>`. Deps/integration: Windows path normalization in depfile emission. Risks/study: case-insensitive dedup is essential for stable builds.

## `sources/llvm-project/clang/test/Frontend/dependency-gen.c`
Purpose: general dependency-generation coverage for include paths, `-include`, relative-path normalization, sanitizer ignorelists, and system-vs-user dep modes. Symbols/config: `x.h`, `%t.ignorelist*`, resource-dir ignorelist. Deps/integration: depfile emitter and sanitizer resource inclusion. Risks/study: some deps are implicit resources rather than source includes.

## `sources/llvm-project/clang/test/Frontend/dependency-generation-crash.c`
Purpose: crash regression when output depfile/object path is unwritable. Symbols/config: nonexistent `%t/doesnotexist/bla.o`. Deps/integration: output-file creation error path. Risks/study: should fail cleanly before crashing.

## `sources/llvm-project/clang/test/Frontend/diag-wrap-colors.cpp`
Purpose: checks colored diagnostic wrapping still prints correct message. Symbols/config: bit-field `float a : 10;`, `-fmessage-length=50 -fcolor-diagnostics`. Deps/integration: colored renderer. Risks/study: wrapping with ANSI escapes can corrupt output.

## `sources/llvm-project/clang/test/Frontend/diagnostic-pipe.c`
Purpose: ensures piping diagnostics disables syntax highlighting while keeping code snippets. Symbols/config: failing `_Static_assert(0, "")`. Deps/integration: terminal-detection logic in renderer. Risks/study: non-TTY output should remain plain text.

## `sources/llvm-project/clang/test/Frontend/diagnostics-option-names.c`
Purpose: verifies displayed diagnostic includes both `-Werror` and original warning group. Symbols/config: sign-compare in `f0`. Deps/integration: option-name annotation in diagnostics. Risks/study: users need precise suppression flag names.

## `sources/llvm-project/clang/test/Frontend/diagnostics-order.c`
Purpose: regression that notes stay adjacent to the command-line errors they explain. Symbols/config: invalid `-verify=-foo`, invalid `-std=bogus`, unsupported `-O999`. Deps/integration: diagnostic sorting/order. Risks/study: ordering affects usability of command-line diagnostics.

## `sources/llvm-project/clang/test/Frontend/diags-interesting-source-region-colors.cpp`
Purpose: tests colored/highlighted “interesting source region” rendering with wrapping, comments, strings, and Unicode. Symbols/config: malformed expressions, undeclared `a`, long strings, emoji comments. Deps/integration: colorized diagnostic printer. Risks/study: color spans and truncation markers must align even with multibyte text.

## `sources/llvm-project/clang/test/Frontend/disable-output.c`
Purpose: ensures disabled emission modes do not leave output files behind. Symbols/config: `-emit-llvm-only`, `-emit-codegen-only`, `not rm %t`. Deps/integration: frontend output suppression. Risks/study: stale outputs can poison build systems.

## `sources/llvm-project/clang/test/Frontend/dump-minimization-hints-cpp20-modules.cpp`
Purpose: checks JSON minimization hints for C++20 modules include only used declaration ranges. Symbols/config: split-file `foo.cppm`/`use.cpp`, namespaces `piecemeal` and `whole`. Deps/integration: module dependency analysis and source-range emission. Risks/study: precise range slicing is the core feature; comments explain only one function per namespace is used.

## `sources/llvm-project/clang/test/Frontend/dump-minimization-hints.cpp`
Purpose: analogous minimization-hints test for Clang modules/module maps. Symbols/config: `foo.cppmap`, `foo.h`, used vs unused declarations/namespaces, `used_by_foo()`. Deps/integration: PCM generation and required-range JSON dump. Risks/study: namespace-partial usage and recursive use should mark only necessary ranges.

## `sources/llvm-project/clang/test/Frontend/embed-bitcode-noopt.c`
Purpose: ensures direct `cc1 -fembed-bitcode=all` embeds pre-optimization bitcode and command-line options. Symbols/config: `bar` always_inline, `foo`, `.llvmbc`, `.llvmcmd`, `-O2`. Deps/integration: object section embedding. Risks/study: embedded IR must reflect frontend stage, not optimized output.

## `sources/llvm-project/clang/test/Frontend/embed-object.c`
Purpose: tests `-fembed-offload-object` lowers an external file into `.llvm.offloading` and metadata. Symbols/config: `@llvm.compiler.used`, `!llvm.embedded.objects`. Deps/integration: offload-object embedding in LLVM IR. Risks/study: metadata/section pairing is ABI-relevant for offload consumers.

## `sources/llvm-project/clang/test/Frontend/exceptions.c`
Purpose: checks `__EXCEPTIONS` is not defined merely from `-fexceptions` in these C/MS-compat modes. Symbols/config: `MS_MODE`, conditional `#error`. Deps/integration: predefined macro policy. Risks/study: exception flags and language macro exposure are intentionally decoupled here.
