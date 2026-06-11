## `sources/llvm-project/clang/test/Lexer/has_feature_undefined_behavior_sanitizer.cpp`
- Purpose/integration: preprocessor regression test for fine-grained `__has_feature(*_sanitizer)` support under many `-fsanitize=` modes, including the global `undefined_behavior_sanitizer` bit and the suppressor flag `-fsanitize-ignore-for-ubsan-feature=*`; depends on `%clang -E`, `FileCheck`, and `x86-registered-target`.
- Risks/study notes: object-size is explicitly tested only with `-O2`, shift has split and aggregate feature bits, and the “ignore” flag must suppress only the matching feature while leaving unrelated sanitizer checks enabled.

## `sources/llvm-project/clang/test/Lexer/has_feature_xray_instrument.cpp`
- Purpose/integration: verifies that `-fxray-instrument` toggles `__has_feature(xray_instrument)` during preprocessing through `%clang_cc1 -E`.
- Risks/study notes: very small surface area, but it locks down feature macro plumbing between driver options and lexer/preprocessor state.

## `sources/llvm-project/clang/test/Lexer/header.cpp`
- Purpose/integration: exercises header-guard diagnostics by including a set of crafted headers and checking warning text/notes under `-Wheader-guard`; depends on `Inputs/*` headers and `FileCheck`.
- Risks/study notes: validates spelling suggestions, repeated-include behavior, and warning count; useful for studying how Clang recognizes likely guards versus false positives.

## `sources/llvm-project/clang/test/Lexer/hexfloat.cpp`
- Purpose/integration: lexer/parser test for hexadecimal floating literals across C++98/11/14/17, including mandatory significand handling and C++17 feature warnings.
- Risks/study notes: also locks down pp-number lexing around `p[+-]`, token pasting, and user-defined-literal suffix ambiguity, which are common regression points in numeric tokenization.

## `sources/llvm-project/clang/test/Lexer/keywords_test.c`
- Purpose/integration: checks keyword classification in C modes using `__is_identifier`, `_Static_assert`, and option combinations such as `-fgnu-keywords`, `-fms-extensions`, and `-fdeclspec`.
- Risks/study notes: covers both current-keyword status and future-compat warnings (`-Wc99-compat`, `-Wc2x-compat`); important because keyword tables vary by language mode and extension flags.

## `sources/llvm-project/clang/test/Lexer/keywords_test.cpp`
- Purpose/integration: C++ keyword table test across C++03/11/20 plus declspec/MS/Borland modes, using `__is_identifier` and type probes for keyword-like fundamental types.
- Risks/study notes: distinguishes standard keywords, extension keywords, and future-keyword warnings; also codifies MS behavior where `static_assert` is treated as a keyword in all modes.

## `sources/llvm-project/clang/test/Lexer/long-long.cpp`
- Purpose/integration: verifies diagnostics for `long long` in C89/C99/C++98/C++11 with `-pedantic-errors`, using a preprocessor expression to force literal parsing.
- Risks/study notes: key study point is mode-sensitive mapping: extension error in older modes, compatibility warning in C++11 with `-Wc++98-compat-pedantic`.

## `sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_include.c`
- Purpose/integration: regression test for `-print-dependency-directives-minimized-source`, ensuring `#include` paths containing `//` are preserved and not treated as comments.
- Risks/study notes: exercises lexer behavior in dependency-minimization mode, where comment stripping must not corrupt include syntax.

## `sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_invalid_error.c`
- Purpose/integration: checks that invalid multi-line `#error` content is discarded while still preserving later dependency-relevant directives in minimized output.
- Risks/study notes: interesting edge is recovery across line continuations and CR/LF handling without losing later `#ifdef` / `#include` structure.

## `sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_invalid_macro_name.c`
- Purpose/integration: confirms minimized-source printing preserves even malformed directives like `#define 0 0` rather than dropping them.
- Risks/study notes: shows the minimizer is syntactic and recovery-oriented, not a semantic validator.

## `sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_pragmas.c`
- Purpose/integration: defines which pragmas survive dependency-directive minimization: `once`, macro push/pop, module import, and include alias are kept; editor-only/warning pragmas are dropped.
- Risks/study notes: valuable for understanding which pragmas affect include state or module semantics versus which are irrelevant to dependency scanning.

## `sources/llvm-project/clang/test/Lexer/minimize_source_to_dependency_directives_utf8bom.c`
- Purpose/integration: tests minimized-source generation from a UTF-8 BOM-prefixed file, using an external input and BOM verification via shell tools.
- Risks/study notes: ensures BOM stripping does not break directive detection; dependency minimization must start after encoding-marker handling.

## `sources/llvm-project/clang/test/Lexer/ms-compatibility.c`
- Purpose/integration: preprocessor test for MS compatibility affecting adjacent wide-string token formation through macro expansion (`L#x` versus `L "aaa"` behavior).
- Risks/study notes: subtle because it targets token spacing/concatenation semantics, not type checking; useful for studying Microsoft-specific preprocessing compatibility.

## `sources/llvm-project/clang/test/Lexer/ms-extensions.c`
- Purpose/integration: lexer test for Microsoft integer suffixes (`i8`, `ui64`, `ui128`), GNU imaginary constants, and backslash-newline corner cases under `-fms-extensions` / `-fms-compatibility`.
- Risks/study notes: mixes accepted and rejected suffix combinations, plus width-dependent `__int128` diagnostics; high-value file for literal-suffix parsing rules.

## `sources/llvm-project/clang/test/Lexer/ms-extensions.cpp`
- Purpose/integration: checks reserved-user-defined-literal warning wording in C++98 when MS extensions allow adjacent string/identifier patterns.
- Risks/study notes: this is mostly diagnostic regression coverage for future-C++ parsing ambiguity around literal suffixes.

## `sources/llvm-project/clang/test/Lexer/msdos-cpm-eof.c`
- Purpose/integration: verifies Ctrl-Z (`0x1A`) end-of-file handling and Microsoft-extension warning under `-fms-extensions -Wmicrosoft`.
- Risks/study notes: locks down legacy source-termination behavior; important because the lexer must stop before trailing garbage.

## `sources/llvm-project/clang/test/Lexer/multi-char-constants.c`
- Purpose/integration: confirms warnings for multi-character character constants like `'ab'` and `'abcd'` under pedantic mode.
- Risks/study notes: simple but important lexer/parser boundary case, especially for warning class `-Wfour-char-constants`.

## `sources/llvm-project/clang/test/Lexer/multiple-include.c`
- Purpose/integration: self-including test that uses macro redefinition and conditional compilation to simulate template-like repeated inclusion patterns.
- Risks/study notes: demonstrates how include guards can be deliberately bypassed to generate multiple specialized definitions; useful for macro/include interaction study.

## `sources/llvm-project/clang/test/Lexer/newline-eof.c`
- Purpose/integration: verifies missing-final-newline diagnostics under `-Wnewline-eof`, while also asserting no pedantic diagnostic in modernized standards behavior.
- Risks/study notes: key point is standards evolution: file-end newline absence should only trigger the dedicated warning, not pedantic mode failures.

## `sources/llvm-project/clang/test/Lexer/numeric-literal-trash.c`
- Purpose/integration: regression test that nested macro expansion around token pasting near numeric text does not produce stray numeric-literal diagnostics.
- Risks/study notes: small file, but it protects against lexer confusion when macro-generated identifiers start with `e` near integers.

## `sources/llvm-project/clang/test/Lexer/pedantic-macro-interplay.c`
- Purpose/integration: tests interaction of `-Wpedantic-macros` with pragma-based macro annotations `deprecated`, `restrict_expansion`, and `final`.
- Risks/study notes: focus is suppression correctness inside annotation pragmas and persistence of macro metadata across `#undef` / includes.

## `sources/llvm-project/clang/test/Lexer/pragma-mark.c`
- Purpose/integration: ensures `#pragma mark` and `_Pragma("mark ...")` tolerate quotes/apostrophes without lexer diagnostics.
- Risks/study notes: purely lexer-facing pragma parsing; good regression target for “free-form text after pragma keyword” handling.

## `sources/llvm-project/clang/test/Lexer/pragma-message.c`
- Purpose/integration: full coverage for `#pragma message`, `#pragma GCC warning`, and `#pragma GCC error`, including both parenthesized and GCC-style forms plus `_Pragma` generation.
- Risks/study notes: locks down exact error/warning categories for malformed payloads; important because these pragmas bypass normal expression parsing.

## `sources/llvm-project/clang/test/Lexer/pragma-message2.c`
- Purpose/integration: preprocesses pragma-message text and checks canonical escaped output for backslashes, quotes, and tab characters.
- Risks/study notes: useful study file for how pragma payload string-literal concatenation and escaping are normalized before re-emission.

## `sources/llvm-project/clang/test/Lexer/pragma-operators.cpp`
- Purpose/integration: tests expansion of C99 `_Pragma` and MS `__pragma` into normalized `#pragma` directives, including wide/UTF/raw string literal spellings and `#line` preservation.
- Risks/study notes: combines preprocessing, token spelling normalization, and MS warning pragma argument normalization; rich source for pragma tokenization rules.

## `sources/llvm-project/clang/test/Lexer/pragma-region.c`
- Purpose/integration: verifies that MS editor-only `#pragma region` / `#pragma endregion` are accepted/ignored, while unknown `#pragma region2` warns.
- Risks/study notes: explicitly notes that mismatched/unclosed regions are not diagnosed yet, which documents an intentional gap.

## `sources/llvm-project/clang/test/Lexer/preamble.c`
- Purpose/integration: tests `-print-preamble` extraction over comments, conditionals, pragmas, and includes until ordinary code begins.
- Risks/study notes: important for tools relying on preamble reuse; shows that directives inside an active preamble region are preserved verbatim.

## `sources/llvm-project/clang/test/Lexer/preamble2.c`
- Purpose/integration: specialized preamble test for a header with a conventional include guard and an include inside the guard.
- Risks/study notes: demonstrates that preamble detection stops before non-directive code even when inside a header guard.

## `sources/llvm-project/clang/test/Lexer/raw-string-dlim-invalid.cpp`
- Purpose/integration: validates diagnostics for invalid raw-string delimiters, specifically illegal `)` and newline in the delimiter prefix.
- Risks/study notes: this is a lexer-only correctness point; malformed raw delimiters are easy places for desynchronization bugs.

## `sources/llvm-project/clang/test/Lexer/raw-string-ext.c`
- Purpose/integration: option-matrix test for raw string literals in C and C++, covering GNU C extensions, `-fraw-string-literals`, `-fno-raw-string-literals`, and standard-enabled C++11 behavior.
- Risks/study notes: important distinction is that C++11+ cannot disable standard raw strings, while C mode can opt in/out; also checks driver warnings for ignored flags.

## `sources/llvm-project/clang/test/Lexer/rdar-8914293.c`
- Purpose/integration: regression for unterminated string/character literals in macro definitions, expecting warnings rather than hard errors for GCC compatibility.
- Risks/study notes: captures recovery policy in preprocessor lexing.

## `sources/llvm-project/clang/test/Lexer/rdr-6096838-2.c`
- Purpose/integration: confirms hexadecimal floating constants in GNU89 mode are accepted but warned as a C99 feature under pedantic mode.
- Risks/study notes: complements the no-diagnostic variant by pinning the mode-dependent warning path.

## `sources/llvm-project/clang/test/Lexer/rdr-6096838.c`
- Purpose/integration: verifies a large hex floating literal parses without diagnostics on i386 and x86_64 default/GNU89 configurations.
- Risks/study notes: useful for target-independent literal parsing correctness with extreme exponents.

## `sources/llvm-project/clang/test/Lexer/size_t-literal.cpp`
- Purpose/integration: comprehensive C++23 lexer/parser test for the `z` / `uz` size-suffix on integer literals, including preprocessor evaluation, case permutations, separators, and invalid combinations.
- Risks/study notes: especially valuable because it covers signedness semantics and rejects interactions with `l`, `ll`, floating literals, and repeated suffixes.

## `sources/llvm-project/clang/test/Lexer/string-literal-encoding.c`
- Purpose/integration: encoding-error test for ISO-8859-1 source bytes embedded in various string-literal kinds (`L`, `u`, `U`, raw, ordinary, `u8`) in C++0x mode.
- Risks/study notes: distinguishes warning-versus-error behavior by literal kind; good reference for source-encoding validation rules.

## `sources/llvm-project/clang/test/Lexer/string-literal-errors.cpp`
- Purpose/integration: checks caret/range diagnostics for many malformed escape sequences inside string literals.
- Risks/study notes: the final large macro definition is a scratch-buffer stressor, so this file is as much about diagnostic source-location stability as about escape parsing.

## `sources/llvm-project/clang/test/Lexer/string_concat.cpp`
- Purpose/integration: verifies rejection of non-standard concatenation across incompatible string literal encodings in C11 and C++11, including raw-string variants in C++.
- Risks/study notes: useful map of what literal-kind combinations Clang intentionally refuses even if some compilers historically accepted them.

## `sources/llvm-project/clang/test/Lexer/token-concat.c`
- Purpose/integration: preprocessor regression that token output preserves sequences like `IDENT.2` and macro-expanded `.*` without accidental retokenization.
- Risks/study notes: protects against token concatenation bugs at the lexer/output boundary.

## `sources/llvm-project/clang/test/Lexer/token-concat.cpp`
- Purpose/integration: C++11 preprocessor test for separation between literals and following identifier-like tokens, UDL suffixes, and numeric tails after macro expansion.
- Risks/study notes: valuable for understanding when Clang preserves whitespace to avoid forming new tokens accidentally.

## `sources/llvm-project/clang/test/Lexer/unicode-strings.c`
- Purpose/integration: tests Unicode literal forms (`u8`, `u`, `U`, char16_t/char32_t) in C11 and C++11 plus compatibility warnings for older modes.
- Risks/study notes: demonstrates how literal availability and type names interact with compatibility diagnostics rather than outright parse failure.

## `sources/llvm-project/clang/test/Lexer/unicode.c`
- Purpose/integration: broad Unicode lexer test covering whitespace substitution, identifiers, universal escapes, named escapes, mathematical notation warnings, invisible characters, preprocessor handling, and C2x/C++11 divergence.
- Risks/study notes: one of the highest-value lexer edge-case files; many diagnostics encode policy decisions on allowed XID characters, extensions, versioned Unicode support, and preprocessing versus full lexing.

## `sources/llvm-project/clang/test/Lexer/unknown-char.c`
- Purpose/integration: ensures backticks in preprocessing do not spuriously diagnose in this context.
- Risks/study notes: tiny regression guard for “unknown character” handling in raw lexing/E mode.

## `sources/llvm-project/clang/test/Lexer/unsafe-macro.c`
- Purpose/integration: checks that `-Wrestrict-expansion` honors unsafe-macro annotations imported from headers without producing unexpected usesite warnings here.
- Risks/study notes: depends on `Inputs/unsafe-macro*.h`; integration point is macro metadata carried from header annotations into conditional expansion.

## `sources/llvm-project/clang/test/Lexer/update_consecutive_macro_address_space.c`
- Purpose/integration: `-print-stats` regression for source-location allocation when macro-argument expansions are split across multiple file IDs due to long expansions.
- Risks/study notes: this is internal lexer/source-manager behavior; the expected SLoc entry count documents a previous bug around consecutive macro expansion partitioning.

## `sources/llvm-project/clang/test/Lexer/update_consecutive_macro_crash.cpp`
- Purpose/integration: crash regression for macro-argument source-location sizing when parser recovery inserts extra parentheses around `int{,}` inside a macro call.
- Risks/study notes: comments explain the invariant violation: written tokens and recovered tokens disagreed, producing bad source-location partitions.

## `sources/llvm-project/clang/test/Lexer/utf-16.c`
- Purpose/integration: verifies that including a UTF-16 BOM source emits a clear encoding error.
- Risks/study notes: important front-end UX regression; encoding detection must fail early and specifically.

## `sources/llvm-project/clang/test/Lexer/utf8-char-literal.cpp`
- Purpose/integration: tests UTF-8 character literal semantics across C, C23, C++17, and C++20 with/without `char8_t`, including type/signedness and invalid multi-code-unit cases.
- Risks/study notes: high-value semantics file because `u8'c'` changed across standards; it also checks preprocessor constant-evaluation behavior.

## `sources/llvm-project/clang/test/Lexer/utf8-invalid.c`
- Purpose/integration: ensures invalid UTF-8 in source produces diagnostics in normal lexing but not in skipped regions or certain preprocessor-directive contexts.
- Risks/study notes: documents selective validation policy: raw lexing in inactive blocks is intentionally laxer.

## `sources/llvm-project/clang/test/Lexer/warn-date-time.c`
- Purpose/integration: verifies `-Wdate-time` diagnostics for `__TIME__`, `__DATE__`, and `__TIMESTAMP__`, including behavior from a self-included header and under `-Werror=date-time`.
- Risks/study notes: also checks that redefining `__TIME__` silences later expansions; useful for reproducible-build diagnostic plumbing.

## `sources/llvm-project/clang/test/Lexer/warn_binary_literals.cpp`
- Purpose/integration: C++11 compatibility-warning test for binary literals under `-Wc++14-binary-literal` / `-Wc++14-extensions`.
- Risks/study notes: very focused regression for extension classification.

## `sources/llvm-project/clang/test/Lexer/wchar-signedness.c`
- Purpose/integration: predefines test for target-dependent `__WCHAR_UNSIGNED__` and `__WINT_UNSIGNED__` macros across x86, ARM, Thumb, and z/OS triples.
- Risks/study notes: important ABI-facing configuration coverage, since these macros reflect target data model decisions.

## `sources/llvm-project/clang/test/Lexer/wchar.c`
- Purpose/integration: validates wide-string and wide-character literal behavior with custom `-fwchar-type=short -fno-signed-wchar`.
- Risks/study notes: confirms surrogate-pair handling for `L"\U00010000"` and rejects multi-character wide literals.

## `sources/llvm-project/clang/test/LibClang/lit.local.cfg`
- Purpose/integration: local lit config wiring `%libclang` to `libclang.so` and disabling `pipefail`; this shapes how LibClang tests invoke the shared library.
- Risks/study notes: platform-sensitive because the library name is hard-coded to `.so` here.

## `sources/llvm-project/clang/test/Misc/Inputs/diag-unused-source-ranges.h`
- Purpose/integration: tiny helper header defining a non-inline `static` function for unused-source-range diagnostics.
- Risks/study notes: intentionally lacks extra structure; the declaration form matters because warnings reference this header source range.

## `sources/llvm-project/clang/test/Misc/Inputs/include.h`
- Purpose/integration: helper header for include-stack and macro-diagnostic tests, defining `EQUALS` and a deliberately non-guarded `foo` definition guarded only by `FOO_DEFINED`.
- Risks/study notes: comment explicitly says improper guarding is intentional for source-location usage tests.

## `sources/llvm-project/clang/test/Misc/Inputs/working-directory.h`
- Purpose/integration: minimal helper typedef used by tests that need a stable include target.
- Risks/study notes: no standalone behavior; only meaningful through include path / working-directory diagnostics.

## `sources/llvm-project/clang/test/Misc/attr-source-range.cpp`
- Purpose/integration: checks `-fdiagnostics-print-source-range-info` for attribute argument/source ranges on declaration attributes and parameter attributes.
- Risks/study notes: good reference for how attribute diagnostics map both attribute payloads and affected declarations.

## `sources/llvm-project/clang/test/Misc/backend-optimization-failure-nodbg.cpp`
- Purpose/integration: verifies backend optimization-failure warnings still surface without debug info, using a loop vectorization failure.
- Risks/study notes: ties frontend warning locations to backend pass failures; target-registered requirement shows it depends on real codegen.

## `sources/llvm-project/clang/test/Misc/backend-optimization-failure.cpp`
- Purpose/integration: same optimization-failure scenario as the nodbg variant, but with line-tables-only debug info enabled.
- Risks/study notes: compares diagnostic quality when debug metadata is present; useful for backend/frontend diagnostic handoff study.

## `sources/llvm-project/clang/test/Misc/backend-stack-frame-diagnostics-attributes.cpp`
- Purpose/integration: checks whether `-fwarn-stack-size` becomes an LLVM IR function attribute and that pragma-ignored `-Wframe-larger-than` suppresses attribute emission.
- Risks/study notes: important integration test between frontend diagnostic state and IR-level codegen configuration.

## `sources/llvm-project/clang/test/Misc/backend-stack-frame-diagnostics-fallback.cpp`
- Purpose/integration: ensures backend stack-frame warnings fall back to raw LLVM diagnostics for thunks where Clang cannot provide a richer source-mapped diagnostic.
- Risks/study notes: covers ABI-generated symbols and thunk names; valuable for unresolved-codegen paths.

## `sources/llvm-project/clang/test/Misc/backend-stack-frame-diagnostics.cpp`
- Purpose/integration: broad stack-frame diagnostic test over ordinary functions, ignored-pragmas, local-class ctors, lambdas, and blocks, including self-include/system-header behavior.
- Risks/study notes: documents that backend diagnostics are still emitted from system headers; also checks driver acceptance during link-only invocations.

## `sources/llvm-project/clang/test/Misc/caret-diags-macros.c`
- Purpose/integration: exhaustive caret/backtrace diagnostic test for macro expansion sites, nested macros, variadics, token pasting, precedence hints, and format warnings.
- Risks/study notes: this is a major diagnostic-rendering regression file; source ranges through macro layers are the central study topic.

## `sources/llvm-project/clang/test/Misc/caret-diags-multiline.cpp`
- Purpose/integration: tests multiline caret diagnostics under a max-line budget, ensuring interesting code is prioritized and ranges render correctly across multiple lines.
- Risks/study notes: also covers template-substitution notes and multiple highlighted ranges; valuable for diagnostic snippet selection logic.

## `sources/llvm-project/clang/test/Misc/caret-diags-scratch-buffer.c`
- Purpose/integration: regression that scratch-buffer caret diagnostics do not leak preceding token text during macro pasting.
- Risks/study notes: protects diagnostic source extraction around temporary lexer buffers.

## `sources/llvm-project/clang/test/Misc/cc1as-as-secure-log-file.s`
- Purpose/integration: assembler-driver test for `-as-secure-log-file`, checking emitted secure log content from `.secure_log_unique`.
- Risks/study notes: ABI/tooling-relevant because it exercises assembler-side logging rather than C/C++ compilation.

## `sources/llvm-project/clang/test/Misc/cc1as-asm-debug.s`
- Purpose/integration: verifies `cc1as` asm output with DWARF debug sections on an effectively empty file and checks emitted relative file paths.
- Risks/study notes: important for assembler debug-info plumbing and path normalization.

## `sources/llvm-project/clang/test/Misc/cc1as-asm.s`
- Purpose/integration: smoke test that `cc1as` can emit assembly text for a Darwin x86_64 triple.
- Risks/study notes: minimal coverage, mainly command-path sanity.

## `sources/llvm-project/clang/test/Misc/cc1as-compress.s`
- Purpose/integration: checks assembler support for compressed debug sections via zlib/zstd and inspects resulting ELF section flags/content.
- Risks/study notes: binary-tooling relevant; section flag combinations and decompression markers are the main stable contract.

## `sources/llvm-project/clang/test/Misc/cc1as-crel.s`
- Purpose/integration: verifies `--crel` produces a `.crel.text` section in assembler object output.
- Risks/study notes: very targeted relocation-format coverage.

## `sources/llvm-project/clang/test/Misc/cc1as-darwin-target-variant-sdk-version.s`
- Purpose/integration: Mach-O assembler test for combined primary/variant target load commands, validating macOS min-version plus Catalyst `LC_BUILD_VERSION` SDK fields.
- Risks/study notes: ABI-facing; load-command encoding must match target-triple and SDK option interplay.

## `sources/llvm-project/clang/test/Misc/cc1as-darwin-target-variant-triple.s`
- Purpose/integration: similar Mach-O variant-target test, but only for variant triple without explicit variant SDK version.
- Risks/study notes: confirms default “SDK: n/a” behavior for the variant build version command.

## `sources/llvm-project/clang/test/Misc/cc1as-debug-format.s`
- Purpose/integration: tests `cc1as` DWARF32 defaulting and explicit `-gdwarf32` / `-gdwarf64` behavior in both `.debug_info` and `.debug_line`.
- Risks/study notes: useful binary-format reference for assembler-generated debug info width.

## `sources/llvm-project/clang/test/Misc/cc1as-defsym.s`
- Purpose/integration: verifies `--defsym A=1` affects conditional assembly and final symbol value.
- Risks/study notes: straightforward option-to-assembler-state propagation check.

## `sources/llvm-project/clang/test/Misc/cc1as-mmapsyms.c`
- Purpose/integration: assembler symbol-table test for `-mmapsyms=implicit` on AArch64, expecting a reduced `.symtab`.
- Risks/study notes: tooling-oriented; symbol-table size/content changes can affect downstream link/debug behavior.

## `sources/llvm-project/clang/test/Misc/cc1as-output-asm-variant.c`
- Purpose/integration: verifies `--output-asm-variant=1` switches emitted syntax from AT&T to Intel for x86 assembly printing.
- Risks/study notes: very stable interface between assembler printer and user-facing syntax selection.

## `sources/llvm-project/clang/test/Misc/cc1as-relax-all.s`
- Purpose/integration: checks `-mrelax-all` causes relaxation of jumps in assembler object output, verified by final encodings.
- Risks/study notes: binary-encoding regression test; exact bytes matter.

## `sources/llvm-project/clang/test/Misc/cc1as-reloc-section-sym.s`
- Purpose/integration: tests `--reloc-section-sym` modes (`default`, `internal`, `none`) and how relocation entries name section/local/temp symbols.
- Risks/study notes: high-value ELF relocation contract coverage; downstream linkers/debuggers may depend on symbol selection strategy.

## `sources/llvm-project/clang/test/Misc/cc1as-sframe.s`
- Purpose/integration: verifies `--gsframe` emits an `.sframe` section from assembler CFI directives.
- Risks/study notes: directly ABI/tooling relevant for stack-unwind metadata generation.

## `sources/llvm-project/clang/test/Misc/cc1as-split-dwarf.s`
- Purpose/integration: tests split DWARF from `cc1as`, ensuring base object and `.dwo` output are partitioned correctly.
- Risks/study notes: important for debug artifact layout; checks actual section placement rather than just option acceptance.

## `sources/llvm-project/clang/test/Misc/clear-ast-before-backend-plugins.c`
- Purpose/integration: verifies `-clear-ast-before-backend` is inhibited when an AST plugin is loaded/invoked, but allowed otherwise.
- Risks/study notes: integration point between memory-optimization behavior and plugin requirements for AST lifetime.

## `sources/llvm-project/clang/test/Misc/clear-ast-before-backend.c`
- Purpose/integration: baseline test for `-clear-ast-before-backend`, its negating flag, and retained decl statistics output.
- Risks/study notes: documents that AST clearing is an optimization path observable through debug logs and stats.

## `sources/llvm-project/clang/test/Misc/constexpr-source-ranges.cpp`
- Purpose/integration: checks source-range reporting for constexpr evaluation failures: `throw`, invalid pointer casts, divide-by-zero, overflow, uninitialized reads, and invalid `throw;`.
- Risks/study notes: runs against both old and experimental constant interpreters, so it protects cross-engine diagnostic parity.

## `sources/llvm-project/clang/test/Misc/constexpr-subobj-init-source-ranges.cpp`
- Purpose/integration: verifies source ranges for constexpr subobject initialization failure when a deleted base constructor blocks derived construction.
- Risks/study notes: narrow but important for constructor/base-subobject diagnostic pinpointing.

## `sources/llvm-project/clang/test/Misc/dev-fd-fs.c`
- Purpose/integration: driver test for reading and writing through `/dev/fd/*` using pipes and regular files, including recursive include from `/dev/fd/0`.
- Risks/study notes: platform/filesystem-sensitive; useful for front-end tooling that compiles streamed input.

## `sources/llvm-project/clang/test/Misc/diag-aka-types.cpp`
- Purpose/integration: validates “aka” type rendering in diagnostics across typedefs, using aliases, namespaces, function types, arrays, and decltype/typeof.
- Risks/study notes: key study point is when Clang elides or preserves alias information to disambiguate otherwise-equal spellings.

## `sources/llvm-project/clang/test/Misc/diag-format.c`
- Purpose/integration: driver/frontend diagnostic-format matrix test for `clang`, `msvc`, and `vi` styles, plus column/no-column differences and old MSVC-version quirks.
- Risks/study notes: high-value output-contract test because IDE/build-system parsers depend on exact formatting.

## `sources/llvm-project/clang/test/Misc/diag-func-call-ranges.c`
- Purpose/integration: checks printed source ranges for too-few and too-many arguments in C function calls.
- Risks/study notes: simple but directly useful for understanding how call-expression and declaration ranges are exposed.

## `sources/llvm-project/clang/test/Misc/diag-func-call-ranges.cpp`
- Purpose/integration: C++ overload variant of call-range diagnostics, especially for candidate notes spanning multiline declarations.
- Risks/study notes: exercises source ranges that cross lines in candidate prototypes.

## `sources/llvm-project/clang/test/Misc/diag-greatergreater.cpp`
- Purpose/integration: validates source ranges and fixits around nested template `>>` token splitting and accidental `>>=` / `>=` reinterpretation.
- Risks/study notes: classic lexer/parser ambiguity file; important for precise range endpoints on split tokens.

## `sources/llvm-project/clang/test/Misc/diag-inline-namespace.cpp`
- Purpose/integration: checks diagnostic name printing with inline namespaces, preferring elision unless needed for uniqueness, and includes a malformed-lookup crash regression.
- Risks/study notes: useful study file for namespace qualification minimization policy in diagnostics.

## `sources/llvm-project/clang/test/Misc/diag-line-wrapping.cpp`
- Purpose/integration: tests message wrapping and snippet suppression, including manually formatted diagnostic sections and omission of snippets for ultra-long lines.
- Risks/study notes: formatting-only, but very important for readability guarantees in CLI diagnostics.

## `sources/llvm-project/clang/test/Misc/diag-macro-backtrace.c`
- Purpose/integration: verifies unlimited macro backtraces under `-fmacro-backtrace-limit=0`, including token-paste expansion notes.
- Risks/study notes: complements the limited-backtrace tests by fixing the full expansion chain contract.

## `sources/llvm-project/clang/test/Misc/diag-macro-backtrace2.c`
- Purpose/integration: regression for macro backtraces through simple object-like to function-like chains, covering both an error and an unused-expression warning.
- Risks/study notes: checks note ordering and exact macro-hop attribution.

## `sources/llvm-project/clang/test/Misc/diag-mapping.c`
- Purpose/integration: tests warning/error mapping interactions among defaults, `-Werror`, specific `-Werror=`, pedantic modes, and `-Wno-error=`.
- Risks/study notes: documents precedence rules in diagnostic severity mapping.

## `sources/llvm-project/clang/test/Misc/diag-mapping2.c`
- Purpose/integration: similar mapping test for `#warning` / `-W#warnings` / `-Wno-cpp`, including global `-w` and override precedence.
- Risks/study notes: useful for preprocessor-diagnostic classification specifically.

## `sources/llvm-project/clang/test/Misc/diag-overload-cand-ranges.cpp`
- Purpose/integration: checks source ranges in overload candidate notes for templates, address spaces, constness loss, bad initializers, invalid `this`, and lvalue requirements.
- Risks/study notes: a dense diagnostic-range regression file spanning several semantic subsystems.

## `sources/llvm-project/clang/test/Misc/diag-presumed.c`
- Purpose/integration: verifies diagnostic locations under `#line` and nested include stacks, contrasting presumed locations with spelling locations.
- Risks/study notes: especially relevant for generated-source workflows and system-header suppression rules.

## `sources/llvm-project/clang/test/Misc/diag-special-chars.c`
- Purpose/integration: regression ensuring diagnostic rendering safely escapes special marker characters like `0x7F`.
- Risks/study notes: protects the printer, not the parser.

## `sources/llvm-project/clang/test/Misc/diag-style.cpp`
- Purpose/integration: tests styled diagnostic snippets: preserving blank lines in ranges and respecting `#line` remapping in snippet gutters.
- Risks/study notes: output-formatting contract for modern rich diagnostics.

## `sources/llvm-project/clang/test/Misc/diag-template-diffing-color.cpp`
- Purpose/integration: validates colored template-diff diagnostics and tree-format rendering for type and qualifier mismatches.
- Risks/study notes: depends on ANSI color output; useful for studying diff-tree visualization of template arguments.

## `sources/llvm-project/clang/test/Misc/diag-template-diffing-cxx11.cpp`
- Purpose/integration: massive regression suite for C++11 template-diff diagnostics under normal, non-elided, and tree modes across many template-argument categories.
- Risks/study notes: this file is effectively a specification for how Clang explains template mismatches; it covers defaults, packs, aliases, qualifiers, pointers, template-template params, non-type args, and conversions.

## `sources/llvm-project/clang/test/Misc/diag-template-diffing-cxx26.cpp`
- Purpose/integration: C++26-focused template-diff test using `auto` non-type parameters and array-decay-like rewriting to pointer values in diagnostics.
- Risks/study notes: documents new diagnostic spelling around deduced `auto` NTTPs and `(no argument)` assignment notes.

## `sources/llvm-project/clang/test/Misc/diag-template-diffing-cxx98.cpp`
- Purpose/integration: C++98 subset of template-diff regression coverage, focusing on integer/default arguments and qualifier conflicts in deduction.
- Risks/study notes: keeps older-mode diagnostic behavior stable without relying on newer language features.

## `sources/llvm-project/clang/test/Misc/diag-template.cpp`
- Purpose/integration: tests default-argument elision in template names printed by diagnostics for class templates, partial specializations, and template-template defaults.
- Risks/study notes: compact but important for user-facing type-name readability in errors and instantiation notes.

## `sources/llvm-project/clang/test/Misc/diag-trailing-null-bytes.cpp`
- Purpose/integration: regression ensuring diagnostics on macro-expanded identifiers are not truncated or corrupted by trailing null bytes in source handling.
- Risks/study notes: tiny but printer/lexer robustness-oriented.

## `sources/llvm-project/clang/test/Misc/diag-unused-source-ranges.cpp`
- Purpose/integration: extensive source-range test for unused warnings on variables, functions, templates, explicit specializations, catch params, member functions, and variable templates.
- Risks/study notes: also covers included-header warnings and macro-assembled identifiers spanning lines.

## `sources/llvm-project/clang/test/Misc/diag-verify.cpp`
- Purpose/integration: exercises the `-verify` expected-diagnostic matcher itself, distinguishing acceptable substring matches from non-matches and checking self-diagnostics.
- Risks/study notes: meta-test for the test harness; critical because many other Clang tests depend on this mechanism.

## `sources/llvm-project/clang/test/Misc/diagnostic-crash.cpp`
- Purpose/integration: crash regression for complex template/overload diagnostics involving callback helper templates.
- Risks/study notes: comments indicate the old failure was in `raw_ostream` while printing diagnostics.

## `sources/llvm-project/clang/test/Misc/driver-verify.c`
- Purpose/integration: checks that `-verify` is rejected by the driver and only accepted through `-Xclang -verify`, while `clang_cc1` still accepts it directly.
- Risks/study notes: important front-end/driver interface boundary.

## `sources/llvm-project/clang/test/Misc/emit-html-insert.c`
- Purpose/integration: smoke test for `-emit-html`, ensuring source text like `<` is HTML-escaped in output.
- Risks/study notes: purely output-encoding focused.

## `sources/llvm-project/clang/test/Misc/emit-html.c`
- Purpose/integration: broader `-emit-html` smoke/regression file mixing `#line`, variadic macros, disabled code, and `_Pragma` directives.
- Risks/study notes: comment highlights why `_Pragma` must be treated carefully during re-lexing in HTML emission.

## `sources/llvm-project/clang/test/Misc/error-limit-multiple-notes.cpp`
- Purpose/integration: verifies `-ferror-limit 1` still emits all notes attached to the first error, then stops before later errors.
- Risks/study notes: important policy distinction between suppressing subsequent errors and suppressing notes for the current one.

## `sources/llvm-project/clang/test/Misc/error-limit.c`
- Purpose/integration: baseline error-limit test for ordinary errors plus attached note suppression after the limit is hit.
- Risks/study notes: simplest reference for fatal “too many errors emitted” behavior.

## `sources/llvm-project/clang/test/Misc/explicit.cpp`
- Purpose/integration: parser/sema test for invalid `explicit(...)` use in block scope and associated converted-constant-expression diagnostics.
- Risks/study notes: packs several parse/sema failures into one construct; useful for newer explicit-specifier support boundaries.

## `sources/llvm-project/clang/test/Misc/ffp-contract.c`
- Purpose/integration: codegen test on AArch64 that `-ffp-contract=fast -O3` enables fusion into `fmadd`.
- Risks/study notes: ABI/codegen relevant and target-specific; exact instruction selection is the contract here.

## `sources/llvm-project/clang/test/Misc/find-diagnostic-id.c`
- Purpose/integration: tests `diagtool find-diagnostic-id` in both forward and reverse directions and its invalid-name error.
- Risks/study notes: tooling-facing, not compiler-front-end behavior.

## `sources/llvm-project/clang/test/Misc/freebsd-arm-size_t.c`
- Purpose/integration: verifies that a FreeBSD ARM-specific `size_t` typedef matches builtin expectations when declaring `malloc`.
- Risks/study notes: ABI/configuration sanity check for system typedef compatibility.

## `sources/llvm-project/clang/test/Misc/include-stack-for-note-flag.cpp`
- Purpose/integration: tests `-fdiagnostics-show-note-include-stack` and its negation for notes caused by includes and macro expansions.
- Risks/study notes: output-policy regression; same semantic error should differ only in include-stack note presence.

## `sources/llvm-project/clang/test/Misc/inline-asm-clobber-warning.c`
- Purpose/integration: ensures inline-asm reserved-register clobber warnings point to the C source location, not generic `<inline asm>`.
- Risks/study notes: backend-originated warning with frontend source mapping; important for actionable diagnostics.

## `sources/llvm-project/clang/test/Misc/integer-literal-printing.cpp`
- Purpose/integration: checks diagnostic printing for integral non-type template arguments, including signed/unsigned widths and enum-underlying character literal spellings.
- Risks/study notes: useful for how Clang renders NTTP values back to source-like forms in errors/notes.

## `sources/llvm-project/clang/test/Misc/loop-opt-setup.c`
- Purpose/integration: LLVM IR test showing pragma-driven full unrolling and infinite-loop deletion behavior at `-O1`, with a C99 versus C11 semantic split.
- Risks/study notes: comments explain forward-progress semantics; this is a front-end pragma plus optimizer interaction file.

## `sources/llvm-project/clang/test/Misc/macro-backtrace.c`
- Purpose/integration: tests macro-expansion backtrace limiting, no-caret formatting, and diagnostic-format propagation using a 12-deep macro chain.
- Risks/study notes: complements full-backtrace tests with limit-skipping behavior and formatter consistency.

## `sources/llvm-project/clang/test/Misc/message-length.c`
- Purpose/integration: validates line-wrapping behavior under various `-fmessage-length` settings and snippet rendering on long diagnostics.
- Risks/study notes: output-format stress test, including a very long line and a pragma comment line with braces.

## `sources/llvm-project/clang/test/Misc/misc-source-ranges.cpp`
- Purpose/integration: small source-range regression for bit-field width expressions and strict function-pointer cast diagnostics.
- Risks/study notes: demonstrates range printing for nontrivial declarator fragments.

## `sources/llvm-project/clang/test/Misc/no-warn-in-system-macro.c`
- Purpose/integration: ensures warnings (`-Wdouble-promotion`) are suppressed when originating from macros in a system header, even when invoked from user code.
- Risks/study notes: depends on `-isystem` include classification; useful for warning-origin policy.

## `sources/llvm-project/clang/test/Misc/no-warn-in-system-macro.c.inc`
- Purpose/integration: helper system-header macro implementing `isnan` through size-based dispatch.
- Risks/study notes: intentionally macro-heavy to trigger potential promotion warnings from system context.

## `sources/llvm-project/clang/test/Misc/noexecstack.c`
- Purpose/integration: checks `-mnoexecstack` in both compiler and assembler paths, expecting a `.note.GNU-stack` section, and confirms absence without the flag on raw `.s`.
- Risks/study notes: ELF metadata contract relevant to linker/kernel executable-stack behavior.

## `sources/llvm-project/clang/test/Misc/ppc-inline-asm-clobber-warning.c`
- Purpose/integration: PowerPC counterpart to the ARM clobber warning test, covering `r1`, numeric register `1`, and `sp` aliases.
- Risks/study notes: ensures alias normalization in diagnostics and proper source-location reporting.

## `sources/llvm-project/clang/test/Misc/pragma-attribute-cxx.cpp`
- Purpose/integration: C++ AST/semantic test for `#pragma clang attribute push/pop`, applying GNU and C++11 attributes across records, methods, namespaces, aliases, catch variables, lambdas, and globals.
- Risks/study notes: key integration point is attribute propagation to declarations created in varied syntactic contexts, verified through AST dump shape.

## `sources/llvm-project/clang/test/Misc/pragma-attribute-strict-subjects.c`
- Purpose/integration: validates subject-matcher contradiction detection and strict-subject enforcement for `#pragma clang attribute`, especially with `abi_tag`.
- Risks/study notes: this file documents matcher semantics (`any`, negation, redundancy) and recovery after pragma errors.

## `sources/llvm-project/clang/test/Misc/predefines.c`
- Purpose/integration: smoke test that Clang predefines and system headers permit `<stdint.h>` in freestanding C89 pedantic mode without diagnostics.
- Risks/study notes: configuration/headers sanity check rather than lexer/parser behavior.

## `sources/llvm-project/clang/test/Misc/printer.c`
- Purpose/integration: ensures LLVM pass printer hooks (`-print-before-all`, `-print-after-all`) are wired through `clang_cc1 -emit-llvm`.
- Risks/study notes: tooling/debugging integration only; pass-name stability matters.


