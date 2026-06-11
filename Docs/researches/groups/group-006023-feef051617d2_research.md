## `sources/llvm-project/clang/test/Preprocessor/arm-target-features.c`
Purpose: exhaustive ARM/AArch32 predefines regression test using `%clang -E -dM` plus `FileCheck`. Important symbols/configuration: checks `__ARM_ARCH*`, `__ARM_FP`, Neon/HWDiv/DSP/CRC/CMSE/MVE/BF16/CDE/crypto/PACBTI macros across `-target`, `-march`, `-mcpu`, `-mfpu`, `-mfloat-abi`, `-mhwdiv`, `-mcmse`, `-mbranch-protection`, and ABI variants. Dependencies: Clang driver/cc1 ARM target parsing and FileCheck prefix matching. Integration role: locks compiler-driver-to-preprocessor ABI for feature macros consumed by headers, libc, and target-specific code. Risks: very broad surface means fragile updates when defaults or ARM architecture tables change; a few prefix typos in checks would be easy to miss during edits. Study notes: read by feature family rather than top-to-bottom; it documents many implication rules such as `+fp16fml` implying FP16, `+nosimd` disabling dependent macros, and v8.1-M PAC/BTI macro encoding.

## `sources/llvm-project/clang/test/Preprocessor/arm64_32.c`
Purpose: verifies distinct predefines for Apple `arm64_32` versus full `arm64`. Important symbols/configuration: `__ARM64_ARCH_8_32__` for `arm64_32-apple-ios`, `__ARM64_ARCH_8__` for `arm64-apple-ios`. Dependencies: `%clang_cc1 -triple=... -E -dM`. Integration role: protects ABI split between 32-bit pointer arm64_32 and normal arm64 headers. Risks: tiny test, but any target canonicalization change can silently break platform macro expectations. Study notes: this is purely about triple-to-macro mapping.

## `sources/llvm-project/clang/test/Preprocessor/arm64e.c`
Purpose: checks arm64e-specific Apple predefines. Important symbols/configuration: expects `__ARM64_ARCH_8__`, `__PTRAUTH_INTRINSICS__`, `__arm64__`, `__arm64e__`. Dependencies: `%clang_cc1 -triple=arm64e-apple-ios`. Integration role: validates pointer-authentication-capable target exposure to headers and builtin users. Risks: if arm64e feature gating changes, this catches the user-visible macro contract immediately. Study notes: `__PTRAUTH_INTRINSICS__` is the notable differentiator.

## `sources/llvm-project/clang/test/Preprocessor/assembler-with-cpp.c`
Purpose: exercises preprocessor behavior in `-x assembler-with-cpp` mode, especially permissive handling of tokens normally invalid in C/C++. Important symbols/configuration: `__ASSEMBLER__`, token-pasting edge cases, unknown `#` directives passthrough, unmatched quotes, `-fdollars-in-identifiers`, stringization/pasting around assembler syntax. Dependencies: cc1 preprocessor mode for assembly, FileCheck strict whitespace. Integration role: prevents C preprocessor rules from over-constraining `.S` workflows. Risks: assembler-with-cpp has many special cases; whitespace-sensitive output changes can break downstream assemblers. Study notes: useful map of where Clang deliberately relaxes diagnostics or preserves raw text.

## `sources/llvm-project/clang/test/Preprocessor/avr-atmega328p.c`
Purpose: validates AVR predefined macros for `atmega328p`. Important symbols/configuration: `__AVR_ARCH__ 5`, `__AVR_ATmega328P__`, presence of `__AVR_HAVE_LPMX__`, `MOVW`, `MUL`, absence of `EIJMP_EICALL`. Dependencies: `%clang_cc1 -triple avr-unknown-unknown -target-cpu atmega328p -E -dM`. Integration role: keeps device-specific AVR feature macros aligned with backend target tables. Risks: target-cpu spelling or feature inventory drift would break embedded headers. Study notes: compare with `attiny104` for how per-MCU capability macros vary.

## `sources/llvm-project/clang/test/Preprocessor/avr-attiny104.c`
Purpose: validates AVR macros for `attiny104`. Important symbols/configuration: `__AVR_ARCH__ 100`, `__AVR_ATtiny104__`, explicit absence of `__AVR_HAVE_MUL__`. Dependencies: AVR target tables and predefines emission. Integration role: confirms tiny AVR cores expose a different architecture class than classic AVR5 devices. Risks: high sensitivity to MCU capability database updates. Study notes: complements the previous test by showing lack of multiply hardware is part of the macro ABI.

## `sources/llvm-project/clang/test/Preprocessor/avr-common.c`
Purpose: checks AVR-common predefines across normal AVR and `avrtiny` variants. Important symbols/configuration: always `AVR`, `__AVR`, `__AVR__`, `__ELF__`; `__AVR_TINY__` only for tiny targets. Dependencies: cc1 AVR triples/CPUs and FileCheck multi-prefixes. Integration role: stabilizes generic macros used by libc headers regardless of exact MCU. Risks: shared macros are easy to regress while adding new AVR families. Study notes: simple coverage split between “AVR” and “TINY”.

## `sources/llvm-project/clang/test/Preprocessor/bigoutput.c`
Purpose: crash regression for very large preprocessor output sent directly to a console. Important symbols/configuration: recursive macro expansion `M0`..`M14`; `REQUIRES: console`; output to `/dev/tty`. Dependencies: host console environment and cc1 preprocessor streaming. Integration role: guards buffering/line-ending bugs in raw PP output. Risks: environment-specific; little semantic checking beyond “does not crash”. Study notes: this is a stress test, not a correctness oracle.

## `sources/llvm-project/clang/test/Preprocessor/bpf-predefined-macros.c`
Purpose: verifies BPF target and CPU-version feature macros by observing which guarded declarations survive preprocessing. Important symbols/configuration: `__bpf__`, `__BPF__`, `__BPF_CPU_VERSION__`, and feature macros like `__BPF_FEATURE_JMP_EXT`, `ALU32`, `LDSX`, `MOVSX`, `GOTOL`, `MAY_GOTO`, `ATOMIC_MEM_ORDERING`, etc., across `-mcpu=v1..v4,generic,probe`. Dependencies: BPF target feature mapping in Clang driver/cc1. Integration role: protects source-level feature detection for eBPF programs. Risks: feature growth means this file likely needs steady maintenance; `probe` special-cases version 0. Study notes: nice example of testing macros by emitting declarations rather than `-dM`.

## `sources/llvm-project/clang/test/Preprocessor/builtin_aux_info.cpp`
Purpose: ensures `__has_builtin` on OpenMP device compilation does not leak host builtins from `-aux-triple`. Important symbols/configuration: `-fopenmp-is-target-device` on `spirv64`, `nvptx64`, `amdgcn`, `aarch64` with `-aux-triple x86_64-linux-unknown`; checks `__builtin_ia32_pause` is unavailable. Dependencies: OpenMP offload compilation pipeline and builtin lookup logic. Integration role: preserves device/host separation in preprocessor feature queries. Risks: aux-target plumbing can accidentally expose host-only builtin namespaces. Study notes: “GOOD” means target-side builtin tables win over auxiliary triple.

## `sources/llvm-project/clang/test/Preprocessor/builtin_line.c`
Purpose: validates `__LINE__` expansion points. Important symbols/configuration: object macro `FOO`, function-like macro `X()`, multiline invocation where the relevant line is the closing `)` line. Dependencies: macro expansion source-location tracking. Integration role: protects standard line semantics relied on by diagnostics, code generators, and metaprogramming. Risks: off-by-one bugs in macro invocation parsing. Study notes: second case is the interesting one.

## `sources/llvm-project/clang/test/Preprocessor/c17.c`
Purpose: checks `__STDC_VERSION__` for `-std=c17` and alias `-std=c18`. Important symbols/configuration: `_Static_assert(__STDC_VERSION__ == 201710L)`. Dependencies: language-standard mode mapping. Integration role: keeps standard-version macro ABI consistent for system headers. Risks: minimal. Study notes: confirms Clang treats C17/C18 identically for this macro.

## `sources/llvm-project/clang/test/Preprocessor/c2x.c`
Purpose: checks `__STDC_VERSION__` for `-std=c2x` and `-std=c23`. Important symbols/configuration: asserts `202311L`. Dependencies: standard mode macro initialization. Integration role: ensures C23 feature-test macro exposure matches finalized WG14 value. Risks: low; this test must track standardization decisions. Study notes: documents the post-finalization value.

## `sources/llvm-project/clang/test/Preprocessor/c2y.c`
Purpose: temporary check for future-C mode macro monotonicity. Important symbols/configuration: `static_assert(__STDC_VERSION__ > 202311L)` under `-std=c2y`. Dependencies: current experimental standard mode. Integration role: avoids accidentally reusing the C23 version value in next-draft mode. Risks: intentionally loose until WG14 assigns a final number. Study notes: marked FIXME for eventual exact-value assertion.

## `sources/llvm-project/clang/test/Preprocessor/c90.c`
Purpose: C89 preprocessing diagnostics regression for malformed macro names and comment preservation. Important symbols/configuration: bad macro names using `` ` ``, `!`, `$`; `-pedantic-errors`; checks only ordinary comment survives output. Dependencies: preprocessor lexer diagnostics and comment handling. Integration role: preserves strict C89 token rules. Risks: lexer policy changes may alter error/warning classification. Study notes: mixes diagnostics and output assertions.

## `sources/llvm-project/clang/test/Preprocessor/c99-6_10_3_3_p4.c`
Purpose: standards example for `#`/`##` interaction and stringization. Important symbols/configuration: `hash_hash`, `mkstr`, `in_between`, `join`; expects `"x ## y"`. Dependencies: macro replacement ordering per C99 6.10.3.3p4. Integration role: standard conformance anchor for token pasting/stringizing. Risks: small but sensitive to expansion-order bugs. Study notes: useful canonical testcase for “macro-generated `##` inside stringization”.

## `sources/llvm-project/clang/test/Preprocessor/c99-6_10_3_4_p5.c`
Purpose: reproduces the C99 6.10.3.4p5 macro expansion example. Important symbols/configuration: nested macros `f/g/h/m/t/p/q/r/str`, variadic-ish comma interactions, token pasting with empty args. Dependencies: full replacement-list rescanning behavior. Integration role: high-value conformance regression for complex macro expansion rules. Risks: hard to read; modifications can accidentally change the normative example structure. Study notes: best read against the expected output lines.

## `sources/llvm-project/clang/test/Preprocessor/c99-6_10_3_4_p6.c`
Purpose: another standard example covering stringization, concatenation, and comment removal. Important symbols/configuration: `debug`, `INCFILE`, `glue/xglue`, `HIGHLOW/LOW`, embedded comments inside macro args. Dependencies: preprocessing-token preservation and rescan semantics. Integration role: standard example regression for quote escaping and macro-indirect include spelling. Risks: whitespace/comment handling matters. Study notes: the `include "vers2.h"` output is a preprocessor-text correctness check, not a real include.

## `sources/llvm-project/clang/test/Preprocessor/c99-6_10_3_4_p7.c`
Purpose: tests token pasting with empty arguments from the standard example. Important symbols/configuration: `t(x,y,z) x ## y ## z`; cases like `t(,4,5)` and `t(,,)`. Dependencies: `##` behavior with omitted tokens. Integration role: protects empty-argument pasting semantics. Risks: easy to regress if macro-paste cleanup rules change. Study notes: expected trailing empty element after `t(,,)` is the key detail.

## `sources/llvm-project/clang/test/Preprocessor/c99-6_10_3_4_p9.c`
Purpose: validates variadic macros from C99 example. Important symbols/configuration: `debug(...)`, `showlist(...)`, `report(test, ...)`; stringization of `__VA_ARGS__` and conditional usage. Dependencies: variadic macro parsing and expansion. Integration role: conformance lock for C99 variadics. Risks: low. Study notes: demonstrates both raw forwarding and stringized argument lists.

## `sources/llvm-project/clang/test/Preprocessor/clang_headers.c`
Purpose: smoke test that builtin headers remain includable in freestanding preprocessing. Important symbols/configuration: `#include <limits.h>` under `%clang_cc1 -ffreestanding -E`. Dependencies: Clang resource headers/header search. Integration role: catches missing or broken builtin header installation. Risks: minimal coverage; only checks inclusion succeeds. Study notes: this is an infrastructure canary.

## `sources/llvm-project/clang/test/Preprocessor/comment_save.c`
Purpose: checks comment preservation with `-C` and pragma expansion ordering. Important symbols/configuration: line and block comments, `_Pragma("unknown")`, `_Pragma("comment(\"abc\")")`, `-fminimize-whitespace`. Dependencies: comment retention and pragma emission logic. Integration role: ensures preprocessed output modes preserve comments in user-visible places. Risks: whitespace-sensitive; pragma newline insertion is subtle. Study notes: distinguishes known pragma formatting from unknown pragma passthrough.

## `sources/llvm-project/clang/test/Preprocessor/comment_save_if.c`
Purpose: verifies `-CC` preserves comments inside preprocessor directive syntax without diagnostics. Important symbols/configuration: comments around `#if`, `defined`, parentheses, and `#endif`. Dependencies: directive lexer accepting embedded comments. Integration role: stabilizes rewritten preprocessor output for tools consuming commented directives. Risks: low. Study notes: mostly syntax-tolerance coverage.

## `sources/llvm-project/clang/test/Preprocessor/comment_save_macro.c`
Purpose: tests how macro expansions interact with comment preservation under default, `-C`, and `-CC`. Important symbols/configuration: line comment in macro definition `FOO`, comments inside macro parameter lists, variadic macros `M2/M3`. Dependencies: macro body tokenization versus comment stripping modes. Integration role: keeps preprocessed-output modes predictable for generated sources. Risks: comment-retention behavior is mode-dependent and easy to accidentally normalize away. Study notes: compare three output modes; `-CC` preserves comments inside macro-expanded text.

## `sources/llvm-project/clang/test/Preprocessor/constants.c`
Purpose: ensures oversized integer literals in preprocessor expressions are diagnosed even in unevaluated subexpressions, but not in wholly skipped blocks. Important symbols/configuration: huge literal `999...999`, conditional/short-circuit/`#elif` cases. Dependencies: PP constant parsing and conditional liveness handling. Integration role: regression for GH134658 and standards-mandated token validation timing. Risks: delicate balance between semantic validation and skipped-region suppression. Study notes: distinguish “unevaluated operand inside live `#if`” from “text inside skipped `#if 0`”.

## `sources/llvm-project/clang/test/Preprocessor/csky-target-features.c`
Purpose: validates CSKY target predefines. Important symbols/configuration: uppercase/lowercase forms of `__CK810__`, `__CKCORE__`, `__CSKYABI__`, endianness macros `__CSKYLE__`, `__cskyLE__`. Dependencies: CSKY target info macro emission. Integration role: freezes compiler-provided ABI/ISA macros for CSKY builds. Risks: low but architecture support is niche, so regressions may otherwise go unnoticed. Study notes: explicitly checks both legacy uppercase and lowercase spellings.

## `sources/llvm-project/clang/test/Preprocessor/cxx_and.cpp`
Purpose: verifies alternative token `and` is equivalent to `&&` in preprocessor expressions. Important symbols/configuration: conditional definitions of `X` and `Y`; compare resulting `int a = X == Y;`. Dependencies: C++ operator-name tokenization in preprocessor. Integration role: protects C++ alternative-token support. Risks: trivial but foundational for operator-name handling. Study notes: same pattern repeats across several neighboring tests.

## `sources/llvm-project/clang/test/Preprocessor/cxx_bitand.cpp`
Purpose: checks `bitand` behaves like `&` in `#if`. Important symbols/configuration: compare `A bitand B` with `A & B`. Dependencies: alternative-token mapping. Integration role: same as above for bitwise-and spelling. Risks: low. Study notes: chosen values verify truthiness rather than full arithmetic output.

## `sources/llvm-project/clang/test/Preprocessor/cxx_bitor.cpp`
Purpose: checks `bitor` maps to `|` in `#if`. Important symbols/configuration: four `A/B` value combinations drive expected `X/Y`. Dependencies: preprocessor expression parser alternative tokens. Integration role: operator-name conformance. Risks: low. Study notes: covers all boolean cases.

## `sources/llvm-project/clang/test/Preprocessor/cxx_compl.cpp`
Purpose: checks `compl` maps to `~`. Important symbols/configuration: compares `compl 0 bitand A` with `~0 & A`. Dependencies: alternative unary operator tokenization. Integration role: same operator-name coverage. Risks: low. Study notes: combines two operator names in one test.

## `sources/llvm-project/clang/test/Preprocessor/cxx_not.cpp`
Purpose: checks `not` maps to `!` in `#if`. Important symbols/configuration: `not defined(A)` versus `! defined(A)`. Dependencies: preprocessor parser keyword-operator support. Integration role: keeps C++ preprocessor expression semantics aligned with the core language. Risks: low. Study notes: focuses on `defined` operand spelling.

## `sources/llvm-project/clang/test/Preprocessor/cxx_not_eq.cpp`
Purpose: checks `not_eq` maps to `!=`. Important symbols/configuration: `A not_eq B` versus `A != B`. Dependencies: alternative comparison operator handling. Integration role: token spelling parity. Risks: low. Study notes: simple equivalence harness.

## `sources/llvm-project/clang/test/Preprocessor/cxx_oper_comma.cpp`
Purpose: tests rejection of comma operators in C++ preprocessor expressions across standards, including C++23 `#embed` parameter parsing. Important symbols/configuration: top-level comma, comma in conditional, parenthesized comma, malformed `#embed ... limit(1, 2)`. Dependencies: C++ PP expression grammar and diagnostics, with standard-version-specific verification prefixes. Integration role: enforces a recently clarified rule set around CWG3017 and forbids accidental acceptance. Risks: wording of diagnostics may shift when parser recovery changes. Study notes: distinguishes “expected end of line” from specific “comma operator in operand of #if”.

## `sources/llvm-project/clang/test/Preprocessor/cxx_oper_keyword.cpp`
Purpose: tests C++ operator-keyword behavior in macros and `#if`, including `-fno-operator-names`. Important symbols/configuration: `and`, `xor`, `or`, `and_eq` as operator spellings versus macro names; expected diagnostics gated by `OPERATOR_NAMES`. Dependencies: lexer keyword classification and PP recovery. Integration role: protects standards mode versus GNU/MS compatibility around keyword macros. Risks: recovery paths intentionally continue after errors, so diagnostics ordering matters. Study notes: useful for understanding when operator names are identifiers versus reserved tokens.

## `sources/llvm-project/clang/test/Preprocessor/cxx_oper_keyword_ms_compat.cpp`
Purpose: verifies `-fms-extensions` allows defining away all C++ keywords, including operator names. Important symbols/configuration: mass `#define` list for essentially every keyword; prior use of operators before redefinition. Dependencies: MS compatibility mode in lexer/preprocessor. Integration role: preserves MSVC source compatibility. Risks: broad keyword list means any exception in MS mode will break this fast. Study notes: after definitions, the file simply emits each token to prove it preprocesses away.

## `sources/llvm-project/clang/test/Preprocessor/cxx_oper_spelling.cpp`
Purpose: checks stringization preserves alternative-token spelling, not canonical operator spelling. Important symbols/configuration: `#define X(A) #A`; `X(and)` უნდა produce `"and"`. Dependencies: token spelling retention during `#` stringization. Integration role: standard conformance for alternative tokens. Risks: low. Study notes: compact but subtle distinction between token kind and source spelling.

## `sources/llvm-project/clang/test/Preprocessor/cxx_or.cpp`
Purpose: checks `or` behaves like `||`. Important symbols/configuration: `defined(A) or defined(B)` versus `||`. Dependencies: alternative-token mapping. Integration role: operator-name coverage. Risks: low. Study notes: same structure as `cxx_and.cpp`.

## `sources/llvm-project/clang/test/Preprocessor/cxx_true.cpp`
Purpose: shows `true`/`false` are preprocessor constants in C++ but not C. Important symbols/configuration: dual `-x c++` and `-x c` runs with `#if true` and `#if false`. Dependencies: language-mode-specific keyword availability in PP expressions. Integration role: keeps C/C++ divergence intentional. Risks: low. Study notes: also verifies `-Wundef` stays quiet in the C++ case.

## `sources/llvm-project/clang/test/Preprocessor/cxx_xor.cpp`
Purpose: checks `xor` maps to `^`. Important symbols/configuration: compare `A xor B` and `A ^ B`. Dependencies: alternative-token mapping. Integration role: completes keyword-operator parity coverage. Risks: low. Study notes: boolean truth table coverage mirrors `cxx_bitor.cpp`.

## `sources/llvm-project/clang/test/Preprocessor/darwin-predefines.c`
Purpose: validates Darwin platform environment macros across macOS, iOS, watchOS, tvOS, DriverKit, and xros on arm64. Important symbols/configuration: `__APPLE__`, `__MACH__`, `__ARM_64BIT_STATE`, `__STDC_NO_THREADS__`, and mutually exclusive `__ENVIRONMENT_*_VERSION_MIN_REQUIRED__` macros derived from target triple versions. Dependencies: Darwin target info and version parsing. Integration role: critical ABI contract for Apple SDK headers selecting platform APIs. Risks: any triple/version-format change can alter exact numeric encoding; platform additions require new coverage. Study notes: focuses on environment macro exclusivity as much as presence.

## `sources/llvm-project/clang/test/Preprocessor/defer-ts.c`
Purpose: tests feature macro gating for the C defer TS flag. Important symbols/configuration: `__STDC_DEFER_TS25755__` should equal `1` only with `-fdefer-ts` in C mode, not in plain C or C++. Dependencies: language-option-driven predefines. Integration role: exposes experimental TS support to headers and user code in a controlled way. Risks: low. Study notes: one of the few tests checking absence by cross-language invocation.

## `sources/llvm-project/clang/test/Preprocessor/dependencies-and-pp.c`
Purpose: regression tests for dependency generation (`-MD/-MF/-MT/-MQ/-MP`) combined with preprocessing output `-E`. Important symbols/configuration: compares PP outputs, checks dependency targets quoting/escaping, multiple `-MT/-MQ`, and self-dependency suppression. Dependencies: Clang driver dependency emitter. Integration role: important for build-system correctness with makefile escaping. Risks: platform quoting rules are subtle; easy to regress without semantic compiler failures. Study notes: each `TESTn` isolates one dependency-format behavior.

## `sources/llvm-project/clang/test/Preprocessor/deprecate-threads-macro-definition-msvc1939.c`
Purpose: checks when `__STDC_NO_THREADS__` stops being defined for newer MSVC compatibility versions in C11. Important symbols/configuration: `-fms-compatibility-version=19.33/19.39/19.40`, `-std=c89/c99/c11`, `arm64ec-windows-msvc`. Dependencies: MSVC-version-specific standard library capability model. Integration role: keeps Clang’s emulation of MSVC thread-support macros aligned with toolset evolution. Risks: version thresholds must track Microsoft behavior precisely. Study notes: only C11 loses the macro at 19.39+; older C modes still define it.

## `sources/llvm-project/clang/test/Preprocessor/directive-invalid.c`
Purpose: recovery test for malformed `defined(...)` syntax when macro-expanding a `)`. Important symbols/configuration: `#define r_paren )`; `#if defined( x r_paren`. Dependencies: directive parser error recovery and note emission. Integration role: ensures useful diagnostics on bad conditional syntax. Risks: low. Study notes: targeted to missing-`)` matching.

## `sources/llvm-project/clang/test/Preprocessor/directives_asm.S`
Purpose: verifies preprocessor directive recognition in real assembly source. Important symbols/configuration: macro expands to `.warning`, non-directive `#not ...` treated as comment, `# 100` ignored as assembler text, `#line 100` changes logical line. Dependencies: integrated assembler plus preprocessor in `.S` mode. Integration role: ensures C-preprocessor directives and assembler comment conventions coexist. Risks: line-marker handling in assembly is intentionally different from C and can regress. Study notes: the line-number warning locations are the core observable.

## `sources/llvm-project/clang/test/Preprocessor/disabled-cond-diags.c`
Purpose: ensures skipped `#if 0` regions suppress lexer/parser diagnostics. Important symbols/configuration: trigraph-like tokens and invalid backticks inside dead block. Dependencies: conditional-skipping mode. Integration role: avoids noisy/incorrect errors from unreachable PP text. Risks: low. Study notes: pure “no diagnostics in disabled branch” coverage.

## `sources/llvm-project/clang/test/Preprocessor/disabled-cond-diags2.c`
Purpose: more detailed skipped-conditional diagnostic timing test. Important symbols/configuration: junk after `#endif`, invalid `#if 1 junk`, and many bad directives inside `#if 0` that should only surface once branch closes. Dependencies: PP conditional stack and delayed diagnostics behavior. Integration role: preserves user-friendly suppression rules in dead code. Risks: recovery changes can reorder or duplicate diagnostics. Study notes: especially checks that dead invalid directives stay silent until the controlling conditional becomes live again.

## `sources/llvm-project/clang/test/Preprocessor/dump-macros-spacing.c`
Purpose: checks `-dD` macro dumping preserves spacing/line markers sanely. Important symbols/configuration: only grep for `stdin` non-define lines after a small comment block and a macro. Dependencies: PP macro dump output formatting. Integration role: lightweight regression for spacing around dump output. Risks: weak oracle; mostly a formatting canary. Study notes: named for spacing, but test just filters dumped output structure.

## `sources/llvm-project/clang/test/Preprocessor/dump-macros-undef.c`
Purpose: ensures `-dD` prints both `#define` and `#undef` events. Important symbols/configuration: `#define X 3` followed by `#undef X`. Dependencies: macro-dump output mode. Integration role: important for tools reconstructing macro history. Risks: low. Study notes: also checks file line marker precedes dump.

## `sources/llvm-project/clang/test/Preprocessor/dump-options.c`
Purpose: smoke test that both `-dD` and `-dM` emit predefined macros like `__INTMAX_MAX__`. Important symbols/configuration: simple greps. Dependencies: driver option plumbing to preprocessor dump modes. Integration role: build/test infrastructure sanity. Risks: minimal. Study notes: no content validation beyond presence.

## `sources/llvm-project/clang/test/Preprocessor/dump-tokens.cpp`
Purpose: validates `-dump-tokens` token kind, spelling, source locations, and annotations. Important symbols/configuration: `#line 2`, many token classes, leading-space/start-of-line flags, pragma annotation tokens like `annot_pragma_parser_crash`. Dependencies: lexer token dump mode and pragma annotation generation. Integration role: supports tooling/debuggability around lexer output. Risks: highly location-sensitive; any lexer formatting change breaks checks. Study notes: this is a reference sample for interpreting `-dump-tokens`.

## `sources/llvm-project/clang/test/Preprocessor/dump_import.h`
Purpose: tiny header used by import/include dump tests. Important symbols/configuration: `#define DUMP_IMPORT_TESTVAL 1`. Dependencies: inclusion by neighboring tests. Integration role: fixture only. Risks: none. Study notes: no standalone behavior.

## `sources/llvm-project/clang/test/Preprocessor/dump_include.c`
Purpose: verifies `-dI` prints include and imacro events. Important symbols/configuration: `-imacros %S/dump_include.h`, regular include, quoted include, `#include_next`; checks `#__include_macros`, `#include`, `#include_next` lines. Dependencies: header search and dump-include output mode. Integration role: supports dependency/debug tooling. Risks: output formatting and include-path resolution are coupled. Study notes: see comment pointing to `dump_import.m` for similar `#import` coverage.

## `sources/llvm-project/clang/test/Preprocessor/dump_include.h`
Purpose: include fixture for dump tests. Important symbols/configuration: `#pragma once`, `DUMP_INCLUDE_TESTVAL`. Dependencies: used by `dump_include.c`. Integration role: fixture. Risks: none. Study notes: `#pragma once` helps `#include_next` scenarios stay simple.

## `sources/llvm-project/clang/test/Preprocessor/dump_macros.c`
Purpose: verifies exact pretty-printing of macro definitions under `-dM`. Important symbols/configuration: spacing in parameter lists, empty replacement lists, variadic forms `H/I/J`, redefinition winning (`G 2`). Dependencies: macro serialization in dump mode. Integration role: important for compatibility with GCC-style dumped macro text. Risks: formatting-sensitive; not about expansion behavior. Study notes: handy reference for Clang’s canonical dump formatting.

## `sources/llvm-project/clang/test/Preprocessor/dumptokens_phyloc.c`
Purpose: regression for token spelling physical-location reporting under `-dump-tokens`. Important symbols/configuration: macro `TESTPHYLOC` expanded at line 3 col 20. Dependencies: source manager physical/spelling location tracking. Integration role: guards diagnostics/tooling that rely on spelling loc rather than expansion loc. Risks: low. Study notes: grep-based single-assert test.

## `sources/llvm-project/clang/test/Preprocessor/elfiamcu-predefines.c`
Purpose: validates predefines for `i586-intel-elfiamcu`. Important symbols/configuration: `__iamcu`, `__iamcu__`, empty `__USER_LABEL_PREFIX__`, `__WINT_TYPE__ unsigned int`. Dependencies: Intel MCU target info. Integration role: stabilizes niche target macro ABI. Risks: low but niche targets need explicit regression tests to avoid silent breakage. Study notes: mostly confirms target identity.

## `sources/llvm-project/clang/test/Preprocessor/elifdef.c`
Purpose: exercises new `#elifdef`/`#elifndef` directives: control-flow semantics, comments, ordering errors, missing arguments, and extension warnings. Important symbols/configuration: many small conditional blocks with expected `#error` paths; checks `#elifdef after #else`, directive-without-`#if`, and skipped-block argument suppression. Dependencies: C23 PP directive parsing and diagnostics. Integration role: locks down behavior for a recently added directive pair. Risks: many recovery corner cases; diagnostics wording/order can be brittle. Study notes: this is the main semantic test, while `ext-pp-directive.c` focuses on extension warnings.

## `sources/llvm-project/clang/test/Preprocessor/embed-reject-device-files-lin.c`
Purpose: verifies `#embed` rejects Linux device files. Important symbols/configuration: `/dev/urandom`, `/dev/random`, `/dev/zero`, `/dev/null`; `REQUIRES: system-linux`. Dependencies: C23 `#embed` implementation and host file-type checks. Integration role: prevents unsafe/non-deterministic embedding sources. Risks: platform-specific behavior. Study notes: all expected errors use the same “device files are not yet supported” message.

## `sources/llvm-project/clang/test/Preprocessor/embed-reject-device-files-win.c`
Purpose: Windows counterpart for rejecting device-file embedding. Important symbols/configuration: `#embed "NUL" limit(1)` with `REQUIRES: system-windows`. Dependencies: Windows special-file detection. Integration role: same safety boundary as Linux test. Risks: platform naming quirks. Study notes: only `NUL` is covered here.

## `sources/llvm-project/clang/test/Preprocessor/embed___has_embed.c`
Purpose: comprehensive functional test for `__has_embed` statuses and parameter effects. Important symbols/configuration: `__STDC_EMBED_FOUND/NOT_FOUND/EMPTY`, parameters `limit`, `prefix`, `suffix`, `if_empty`, `clang::offset`, unsupported custom namespaces, and relative-path consistency with actual `#embed`. Dependencies: C23 `#embed` feature-test implementation plus embed search paths. Integration role: core user-visible contract for probing embeddable resources. Risks: very sensitive to path resolution and empty-file semantics; comments note a prior search-resolution mismatch bug. Study notes: the relative `./embed___has_embed.c` block is the practical integration check.

## `sources/llvm-project/clang/test/Preprocessor/embed___has_embed_parsing_errors.c`
Purpose: exhaustive parser-recovery test for malformed `__has_embed` expressions and parameters. Important symbols/configuration: missing parens, bad filenames, unknown namespaces, malformed `limit/offset/prefix/suffix/if_empty`, negative values, empty filenames, and nested builtin misuse. Dependencies: preprocessor expression parser plus `__has_embed` sub-parser. Integration role: ensures robust diagnostics and non-crashing recovery for the new builtin. Risks: intentionally heavy on duplicate diagnostics; parser refactors can perturb counts. Study notes: this file is about error surfaces, not feature semantics.

## `sources/llvm-project/clang/test/Preprocessor/embed___has_embed_supported.c`
Purpose: narrower positive test for supported `__has_embed` parameter combinations. Important symbols/configuration: chained `suffix`, `limit`, `prefix`, `clang::offset`, and empty-result transitions to `__STDC_EMBED_EMPTY`. Dependencies: parameter-composition logic. Integration role: complements the big functional file with pure “supported combo” coverage. Risks: low. Study notes: useful quick reference for accepted parameter ordering.

## `sources/llvm-project/clang/test/Preprocessor/embed_art.c`
Purpose: checks embedding a real text file into arrays of `char`, `signed char`, and `unsigned char`, including prefix/suffix composition. Important symbols/configuration: `<media/art.txt>`, sizes 274/275, character spot-checks, prefix/suffix adding NUL or leading zero. Dependencies: `#embed` data emission and parser integration in initializers. Integration role: validates byte-for-byte embedding into multiple element types. Risks: depends on exact fixture contents and newline normalization. Study notes: good concrete model of how `prefix` and `suffix` alter array layout.

## `sources/llvm-project/clang/test/Preprocessor/embed_codegen.cpp`
Purpose: verifies LLVM IR/codegen shape for embedded data in local arrays, structs, constexpr aggregates, and mixed constant/non-constant initializers. Important symbols/configuration: checks constant globals like `@__const._Z3fooi.ca`, use of `llvm.memcpy`, element stores, structs `S1/T/Wrapper`, and `prefix/suffix` interactions. Dependencies: `#embed` frontend lowering, constant evaluation, and IR generation. Integration role: bridges preprocessor embedding with semantic initialization/codegen. Risks: IR checks are brittle to innocuous codegen changes, alignment tweaks, or naming changes. Study notes: distinguishes fully constant aggregates from partially runtime-initialized ones.

## `sources/llvm-project/clang/test/Preprocessor/embed_constexpr.c`
Purpose: tests constant-evaluation representability rules for embedded bytes in C `constexpr` initializers. Important symbols/configuration: `big_char.txt` producing value `255`, errors for narrowing into `char` and `unsigned` with `suffix(-1)`, success for `unsigned char`, `int`, `float`. Dependencies: `#embed` plus constant interpreter and type conversion diagnostics. Integration role: ensures embedded tokens participate in constexpr checking like ordinary literals. Risks: dual interpreter coverage means diagnostics must stay consistent across evaluators. Study notes: exact-representability wording is the key behavior.

## `sources/llvm-project/clang/test/Preprocessor/embed_constexpr.cpp`
Purpose: positive C++ constexpr integration test for `#embed` in function calls, template args, init lists, expressions, aggregates, and `static_assert`. Important symbols/configuration: `<jk.txt>`, `<numbers.txt>`, `Wrapper`, `ST`, comma-expression usage, paren/init-list forms. Dependencies: C++ parser, constant evaluator, and embed token insertion. Integration role: proves `#embed` is usable in rich constant-expression contexts. Risks: broad syntactic surface. Study notes: especially valuable for seeing embed tokens act like comma-separated integer literals in multiple grammar positions.

## `sources/llvm-project/clang/test/Preprocessor/embed_dependencies.c`
Purpose: checks dependency-file emission includes resources referenced by both `__has_embed` and `#embed`. Important symbols/configuration: `-dependency-file -`, `-MT %s.o`, `<jk.txt>` in probe and `"Inputs/single_byte.txt"` in actual embed. Dependencies: dependency collector plus embed path resolution. Integration role: necessary for correct rebuilds when embedded assets change. Risks: easy to forget feature-test-only resources in dependency tracking. Study notes: comment explains the odd structure.

## `sources/llvm-project/clang/test/Preprocessor/embed_empty_file.c`
Purpose: verifies empty filenames are rejected for `#embed` in both chevron and quote forms. Important symbols/configuration: `#embed <>`, `#embed ""`. Dependencies: embed filename parser. Integration role: basic input validation. Risks: low. Study notes: parallels similar `__has_embed` tests.

## `sources/llvm-project/clang/test/Preprocessor/embed_ext_compat_diags.c`
Purpose: tests extension/compatibility diagnostics for `#embed` across C23, pre-C23 C, and C++. Important symbols/configuration: `-pedantic`, `-Wpre-c23-compat`, `-x c++`, guarded by `__has_embed("jk.txt")`. Dependencies: language-mode diagnostic gating. Integration role: keeps new directive surfaced as extension only where appropriate. Risks: warning group names and wording are policy-sensitive. Study notes: one actual `#embed` line carries all expected warning variants.

## `sources/llvm-project/clang/test/Preprocessor/embed_feature_test.cpp`
Purpose: confirms `__has_embed` builtin macro itself is defined in both C and C++ preprocessing. Important symbols/configuration: `#if !defined(__has_embed)`. Dependencies: feature-test builtin registration. Integration role: simple API presence check. Risks: minimal. Study notes: C++ support is treated as extension but builtin exists.

## `sources/llvm-project/clang/test/Preprocessor/embed_file_not_found_chevron.c`
Purpose: checks missing-file diagnostic for chevron `#embed`. Important symbols/configuration: `<nfejfNejAKFe>`. Dependencies: embed header-style search and diagnostics. Integration role: user-facing error quality. Risks: low. Study notes: paired with quoted form next.

## `sources/llvm-project/clang/test/Preprocessor/embed_file_not_found_quote.c`
Purpose: quoted-path missing-file diagnostic for `#embed`. Important symbols/configuration: `"nfejfNejAKFe"`. Dependencies: quoted embed search. Integration role: same as above. Risks: low. Study notes: ensures quoted and chevron forms both mention filename.

## `sources/llvm-project/clang/test/Preprocessor/embed_init.c`
Purpose: validates `#embed` in scalar and aggregate initializers in C. Important symbols/configuration: structs `kitty`, `kitty_kitty`; embedded `<single_byte.txt>` and `<jk.txt>`; `static_assert` on field values. Dependencies: parser integration of `#embed` into initializer grammar. Integration role: basic semantic integration smoke test. Risks: low. Study notes: good minimal examples for single-entity versus multi-field initialization.

## `sources/llvm-project/clang/test/Preprocessor/embed_parameter_if_empty.c`
Purpose: tests `if_empty(...)` behavior and duplicate-parameter diagnostics. Important symbols/configuration: empty vs non-empty resources, fallback token emission, duplicate `if_empty` after other params. Dependencies: embed parameter bookkeeping and empty-resource detection. Integration role: preserves semantics where fallback tokens only apply to empty resources. Risks: duplicate-parameter detection must remain order-independent. Study notes: verifies empty data suppresses actual file bytes entirely.

## `sources/llvm-project/clang/test/Preprocessor/embed_parameter_limit.c`
Purpose: tests `limit(...)` semantics, emptiness transitions, overflow, duplicates, and ban on `defined` in parameter expressions. Important symbols/configuration: positive/zero/negative/oversized limits, `__STDC_EMBED_EMPTY`, file-size clipping, duplicate `limit`, huge integer literal overflow. Dependencies: PP expression evaluation inside embed params and parameter application order. Integration role: defines a major part of the `#embed` API contract. Risks: tricky interaction between preprocessor literal parsing and embed semantics. Study notes: zero-length limit intentionally yields empty resource and disables prefix/suffix.

## `sources/llvm-project/clang/test/Preprocessor/embed_parameter_offset.c`
Purpose: tests Clang extension `clang::offset(...)` for skipping bytes before embedding. Important symbols/configuration: negative/large offsets, empty past-end results, duplicate diagnostics, and `defined` rejection with pedantic extension warning. Dependencies: offset parameter parsing and application before `limit`. Integration role: extension-specific but important for slicing embedded assets. Risks: extension diagnostic policy and 64-bit bounds handling. Study notes: explicit comment says this behavior is documented as matching C23 `defined` restrictions.

## `sources/llvm-project/clang/test/Preprocessor/embed_parameter_prefix.c`
Purpose: checks `prefix(...)` token insertion for non-empty resources and suppression for empty ones, plus duplicate detection. Important symbols/configuration: leading byte before single-byte file; designated initializers into struct `S`; standalone empty-file directive should emit nothing. Dependencies: raw-token capture and conditional emission logic. Integration role: allows embed data to participate in larger initializer lists. Risks: parser recovery if prefix tokens leaked on empty resources. Study notes: demonstrates `prefix` can emit arbitrary token sequences, not just integers.

## `sources/llvm-project/clang/test/Preprocessor/embed_parameter_suffix.c`
Purpose: checks `suffix(...)` analogous to prefix, including struct designated-initializer tail insertion and duplicate detection. Important symbols/configuration: byte suffix after single-byte file, empty-resource suppression. Dependencies: token splicing after embedded bytes. Integration role: same as prefix for trailing tokens. Risks: low. Study notes: paired structure with `embed_parameter_prefix.c`.

## `sources/llvm-project/clang/test/Preprocessor/embed_parameter_unrecognized.c`
Purpose: validates diagnostics for unknown embed parameters and recovery around them. Important symbols/configuration: `unrecognized`, `unrecognized::param`, unknown `bla(2)` before/after `limit(2)`. Dependencies: embed parameter-name parser and skip-to-end recovery. Integration role: user-facing error quality and parser robustness. Risks: easy to regress skipping logic when invalid parameters are followed by valid ones. Study notes: only one invalid-parameter diagnostic is intentionally emitted per directive.

## `sources/llvm-project/clang/test/Preprocessor/embed_parsing_errors.c`
Purpose: analogous to the `__has_embed` error file but for actual `#embed` directives. Important symbols/configuration: malformed filenames, unknown params, broken `limit/offset/prefix/suffix/if_empty` syntax, mismatched delimiters. Dependencies: directive parser and balanced-token scanning for token-sequence params. Integration role: ensures non-crashing, precise diagnostics for bad embed directives. Risks: recovery is complex because `#embed` appears inside an initializer here. Study notes: token-sequence params intentionally accept non-evaluated expressions if delimiters balance.

## `sources/llvm-project/clang/test/Preprocessor/embed_path_chevron.c`
Purpose: positive path-resolution test for chevron `#embed` with `--embed-dir`. Important symbols/configuration: `<single_byte.txt>` should embed `'b'`. Dependencies: embed search path resolution. Integration role: validates include-style search semantics for angle-bracket form. Risks: fixture-dependent. Study notes: contrasted with quoted path next.

## `sources/llvm-project/clang/test/Preprocessor/embed_path_quote.c`
Purpose: positive quoted-path `#embed` lookup test. Important symbols/configuration: `"single_byte.txt"` should embed `'a'`, implying local-directory resolution differs from `--embed-dir` fallback. Dependencies: quoted-path search order. Integration role: locks down search semantics distinction between quote and chevron forms. Risks: path resolution behavior is subtle. Study notes: the different expected byte from the chevron test is the important clue.

## `sources/llvm-project/clang/test/Preprocessor/embed_preprocess_to_file.c`
Purpose: checks preprocessor-to-file output for `#embed` in fully expanded mode and directive-preserving `-dE` mode. Important symbols/configuration: parameter reordering in preserved directive text, expansion of empty-file `if_empty`, and mixed surrounding tokens. Dependencies: PP printing pipeline for new directive. Integration role: important for tools consuming preprocessed source, not just compiled ASTs. Risks: formatting and canonical parameter ordering are easy to change accidentally. Study notes: `/* clang -E -dE */` marker is part of the preserved-directive contract.

## `sources/llvm-project/clang/test/Preprocessor/embed_search_paths.c`
Purpose: smoke test for multiple `--embed-dir` search paths. Important symbols/configuration: two embed dirs, `#embed <jk.txt>`. Dependencies: embed search path list handling. Integration role: basic asset lookup functionality. Risks: minimal. Study notes: no value assertions; success is “no diagnostics”.

## `sources/llvm-project/clang/test/Preprocessor/embed_single_entity.c`
Purpose: tests `#embed` initializing a single scalar entity rather than an array or aggregate. Important symbols/configuration: `const char data = #embed <single_byte.txt>;`. Dependencies: parser acceptance in expression/initializer context. Integration role: proves embedding can collapse to one value. Risks: low. Study notes: simplest scalar-use example.

## `sources/llvm-project/clang/test/Preprocessor/embed_weird.cpp`
Purpose: stress test for unusual `#embed` grammar positions, runtime and constexpr contexts, pointer conversions, templates, `_Generic`, `alignof`, null-byte resources, and error paths. Important symbols/configuration: empty-resource standalone directive, function args, `return`, `static_assert`, template arguments, pointer init from embedded comma-expression, macros feeding `#embed` params, narrowing into signed char, and constexpr constructor failures. Dependencies: nearly every frontend stage touched by `#embed`. Integration role: high-value robustness test for real-world odd syntactic embeddings. Risks: broad and brittle; mixes C and C++ expectations and both constant interpreters. Study notes: especially useful for seeing that embedded data is modeled as comma-separated integer expressions, not as a string literal type.

## `sources/llvm-project/clang/test/Preprocessor/embed_zos.c`
Purpose: z/OS-specific counterpart to `embed_art.c`, ensuring embedding works for an untagged text file after `chtag -r`. Important symbols/configuration: same size/value assertions as `embed_art.c`; `REQUIRES: system-zos`. Dependencies: z/OS file tagging/text handling and embed byte reading. Integration role: platform-compatibility regression for embedded resource I/O. Risks: host-environment dependent. Study notes: content checks mirror the generic test to prove platform parity.

## `sources/llvm-project/clang/test/Preprocessor/empty_file_to_include.h`
Purpose: simple include fixture with normal include guards and no content. Important symbols/configuration: `EMPTY_FILE_TO_INCLUDE_H`. Dependencies: used by typo/empty-include tests. Integration role: fixture only. Risks: none. Study notes: presence as an actually valid header lets typo suggestions be meaningful.

## `sources/llvm-project/clang/test/Preprocessor/empty_va_arg.cpp`
Purpose: checks diagnostics for invoking a variadic macro with no variadic arguments across C17/C23 and C++17/C++20. Important symbols/configuration: `FOO(x, ...)`; standard-version-specific warning texts about extension/compatibility. Dependencies: macro-argument-count rules and language-version diagnostics. Integration role: preserves standards transitions around empty `__VA_ARGS__`. Risks: warning-group wording is policy-sensitive. Study notes: despite `.cpp` suffix, file is run as both C and C++.

## `sources/llvm-project/clang/test/Preprocessor/expr_comma.c`
Purpose: validates comma operator acceptance in C99 but not C89 when unevaluated inside `?:` in `#if`. Important symbols/configuration: `#if 0? 1,2:3`. Dependencies: PP expression grammar by language mode. Integration role: standard conformance edge case. Risks: low. Study notes: comments explain the cross-standard distinction directly.

## `sources/llvm-project/clang/test/Preprocessor/expr_define_expansion.c`
Purpose: tests undefined behavior warning when macro expansion produces `defined`, and recovery for malformed `defined(`. Important symbols/configuration: `#define B defined(A)`, token-pasting macro `TEST(a)`, `INVALID defined(`. Dependencies: PP expression parser, pedantic warning gating. Integration role: keeps Clang’s standards-diagnostic behavior stable for tricky macro-generated `defined`. Risks: warning only under pedantic for some cases, so mode-sensitive. Study notes: one case is intentionally non-warning by default.

## `sources/llvm-project/clang/test/Preprocessor/expr_invalid_tok.c`
Purpose: regression tests for invalid tokens/operators in `#if` expressions and undefined function-like macros. Important symbols/configuration: `1 * * 2`, `4 [ 2`, comma in ternary tail, `FOO(1,2,3)` undefined, `(FOO)(...)`. Dependencies: PP expression parser and macro lookup diagnostics. Integration role: user-facing diagnostic quality. Risks: low. Study notes: covers both tokenization and higher-level grammar errors.

## `sources/llvm-project/clang/test/Preprocessor/expr_liveness.c`
Purpose: verifies short-circuit and conditional liveness suppress division-by-zero and `-Wundef` diagnostics in dead PP subexpressions, but not in live ones. Important symbols/configuration: `MACRO_0/1`, nested ternaries, `#ifdef NO_ERRORS` switch. Dependencies: PP constant evaluator with liveness tracking. Integration role: important for practical use of guard macros in `#if`. Risks: evaluator refactors can accidentally evaluate dead operands. Study notes: one branch intentionally should fail when `NO_ERRORS` is absent.

## `sources/llvm-project/clang/test/Preprocessor/expr_multichar.c`
Purpose: checks multi-character constant evaluation in PP expressions. Important symbols/configuration: `('1234' >> 24) != '1'`. Dependencies: character-literal folding in PP evaluator for i686 little-endian target. Integration role: regression for multichar constant semantics. Risks: target-endianness dependent, so triple is fixed. Study notes: relies on implementation-defined but stable target behavior.

## `sources/llvm-project/clang/test/Preprocessor/expr_usual_conversions.c`
Purpose: tests usual arithmetic conversions and warnings in preprocessor arithmetic, plus shift exception. Important symbols/configuration: negative-to-unsigned warnings in `(-42 + 0U) / -2`; shift expression `(2 << 1U) - 30`. Dependencies: PP evaluator type rules and warning emission. Integration role: keeps PP arithmetic close to C semantic rules. Risks: warning wording can shift. Study notes: comments note shifts intentionally bypass usual conversions.

## `sources/llvm-project/clang/test/Preprocessor/ext-pp-directive.c`
Purpose: checks extension/compatibility diagnostics for `#elifdef`, `#elifndef`, and `#warning` in pre-C23 C and pre-C++23 C++. Important symbols/configuration: distinct verify prefixes for pedantic and compatibility warnings. Dependencies: directive parsing plus standard-version diagnostic policy. Integration role: complements semantic tests by locking warning categories/messages for new directives. Risks: warning policy changes affect many expectations. Study notes: also verifies `#warning foo` emits both extension notice and payload text.

## `sources/llvm-project/clang/test/Preprocessor/extension-warning.c`
Purpose: checks preprocessor-only pedantic extension warnings for extension keywords used after macro expansion, not merely inside macro definitions. Important symbols/configuration: `typeof` via `TY/TY1`. Dependencies: extension-warning timing relative to macro expansion. Integration role: keeps diagnostics from firing too early or too late. Risks: current FIXME notes a known gap for `TY(1)`. Study notes: documents intended behavior boundary clearly.

## `sources/llvm-project/clang/test/Preprocessor/feature_tests.c`
Purpose: broad test of builtin feature-query macros in C: `__has_feature`, `__has_builtin`, `__is_identifier`, target-specific builtin visibility, and macro-argument non-expansion rules. Important symbols/configuration: checks several builtins/features present or absent, MS-only `__builtin_FUNCSIG`, x86 builtin gating, deferred macro expansion via `HAS_BUILTIN/HAS_FEATURE`. Dependencies: preprocessor builtin query implementation and target builtin registries. Integration role: foundational API contract for feature probing in headers and portable code. Risks: huge surface; any builtin registration change can ripple here. Study notes: the `VERIFY` section is essentially a parser test suite for `__is_identifier`.

## `sources/llvm-project/clang/test/Preprocessor/feature_tests.cpp`
Purpose: C++ counterpart for builtin/feature queries, adding `__has_constexpr_builtin`. Important symbols/configuration: C++-only builtins like `__array_rank`, MS-specific `__builtin_FUNCSIG`, constexpr builtin checks for math/vector builtins. Dependencies: C++ builtin registry and constexpr-capability metadata. Integration role: protects user-facing compile-time feature detection. Risks: constexpr builtin status can evolve and requires explicit test updates. Study notes: error cases at end cover malformed `__has_constexpr_builtin` usage.

## `sources/llvm-project/clang/test/Preprocessor/file_name_macro.c`
Purpose: verifies `__FILE_NAME__` expands to basename, including in included headers and MS mixed-separator include paths. Important symbols/configuration: local lines `1:`/`2:`, included helper headers under `include-subdir`, `BADINC` diagnostic path. Dependencies: macro expansion and include spelling/path normalization. Integration role: important for reproducible diagnostics and basename-oriented logging macros. Risks: search-path normalization differs in MS compatibility mode. Study notes: distinguishes `__FILE_NAME__` from full `__FILE__`.

## `sources/llvm-project/clang/test/Preprocessor/file_test.c`
Purpose: tests `__FILE__`/`__BASE_FILE__` rewriting under `-ffile-prefix-map`, `-fmacro-prefix-map`, reproducible vs non-reproducible modes, and path canonicalization. Important symbols/configuration: multiple check prefixes for POSIX/Windows targets, included header through `./Inputs/./...`. Dependencies: source-manager file path canonicalization and prefix mapping. Integration role: critical for reproducible builds and path remapping. Risks: platform path-separator and canonicalization rules are subtle. Study notes: comments document expected removal of `./` and target-specific path rendering.

## `sources/llvm-project/clang/test/Preprocessor/file_test_windows.c`
Purpose: Windows-heavy variant of file-prefix-map tests, including drive letters, case-insensitive matching, reproducible mode, and Windows-vs-Linux target behavior. Important symbols/configuration: mappings to `A:\UNLIKELY_PATH...`, case-mixed `%p/iNPUTS`, and several check prefixes. Dependencies: path mapping logic across host/target path styles. Integration role: ensures remapping remains correct in the hardest path-format scenarios. Risks: very environment-sensitive path normalization; separator preferences can vary. Study notes: this is the definitive test for Windows remapping corner cases.

## `sources/llvm-project/clang/test/Preprocessor/file_to_include.h`
Purpose: simple fixture header that emits `#warning file successfully included`. Important symbols/configuration: just the warning. Dependencies: used by include directive tests. Integration role: observable include success marker. Risks: none. Study notes: convenient because preprocessing diagnostics prove inclusion happened.

## `sources/llvm-project/clang/test/Preprocessor/first-line-indent.c`
Purpose: checks first-line indentation preservation and minimization behavior in preprocessed output. Important symbols/configuration: leading spaces before `foo`/`bar`, `-fminimize-whitespace`, `-P`. Dependencies: PP output formatter. Integration role: protects whitespace-preserving source-to-source preprocessing. Risks: formatting-sensitive. Study notes: three modes show preserve-columns, minimize-columns, and merge-lines behavior.

## `sources/llvm-project/clang/test/Preprocessor/fixed-point.c`
Purpose: verifies a large set of fixed-point predefined macros when `-ffixed-point` is enabled. Important symbols/configuration: `__SFRACT_*`, `__FRACT_*`, `__ACCUM_*`, signed/unsigned variants, epsilon/max/min/fbit/ibit values for x86_64 in C and C++. Dependencies: target fixed-point type model and predefines emission. Integration role: standard-library and embedded code may key off these exact macros. Risks: many numeric literals; target-model changes require broad updates. Study notes: this is declarative ABI coverage, not behavioral arithmetic testing.

## `sources/llvm-project/clang/test/Preprocessor/flt_eval_macro.cpp`
Purpose: tests mapping from `__FLT_EVAL_METHOD__` to glibc-style interpretation and interaction with `#pragma fp eval_method(double)` across x86/ARM/Windows. Important symbols/configuration: derived `__GLIBC_FLT_EVAL_METHOD`, output macros `Name` and `Val`, runs with and without SSE. Dependencies: target floating-point evaluation defaults and pragma handling. Integration role: protects preprocessor-visible FP evaluation macros used by libc headers and math code. Risks: target defaults and pragma semantics are subtle. Study notes: x86 without SSE yields extended-eval-style results; ARM64 stays at `0`.

## `sources/llvm-project/clang/test/Preprocessor/function_macro_file.c`
Purpose: regression for object-like macro followed by `()` across include boundaries. Important symbols/configuration: includes `function_macro_file.h` where `f` expands from a function-like macro name line; grep for `f`. Dependencies: macro expansion timing after inclusion. Integration role: catches corner cases in function-like macro recognition when macro name token and parens are split across files. Risks: obscure but real lexer/parser interaction. Study notes: header defines `f() x` then emits bare `f`; source provides `()`.

## `sources/llvm-project/clang/test/Preprocessor/function_macro_file.h`
Purpose: fixture for previous test. Important symbols/configuration: `#define f() x` followed by token `f`. Dependencies: included by `function_macro_file.c`. Integration role: fixture. Risks: none. Study notes: designed specifically to defer macro invocation until after inclusion.

## `sources/llvm-project/clang/test/Preprocessor/hardware_interference.cpp`
Purpose: verifies command-line override and undef of `__GCC_CONSTRUCTIVE_SIZE` / `__GCC_DESTRUCTIVE_SIZE` produce no diagnostics and dump correctly. Important symbols/configuration: `-D` and `-U` with `-Weverything`, checks presence/absence. Dependencies: predefined-macro override handling. Integration role: lets users/toolchains tune hardware-interference-size macros without noise. Risks: low. Study notes: purely macro-definition policy, not feature semantics.

## `sources/llvm-project/clang/test/Preprocessor/has_attribute.c`
Purpose: exercises `__has_attribute` in C, including positive/negative cases, target-specific attributes, builtin availability, and macro expansion of the queried name. Important symbols/configuration: checks `always_inline`, `warn_unused_result`, `interrupt`, absence of `dllexport/uuid`, and that `__has_cpp_attribute` is not defined in C. Dependencies: attribute registries and macro-expanding query arguments. Integration role: important portable-attribute detection API. Risks: attribute namespace changes can ripple here. Study notes: multiline macro-expansion cases at end prove argument expansion works.

## `sources/llvm-project/clang/test/Preprocessor/has_attribute.cpp`
Purpose: comprehensive C++ feature-test coverage for `__has_cpp_attribute` and `__has_declspec_attribute`, including scoped names, vendor namespaces, standard attributes, ABI-specific `no_unique_address`, and macro-expanded arguments. Important symbols/configuration: `CXX11(x)`, `DECLSPEC(x)`, `_Clang`, `gnu`, `msvc`, standard attribute year values. Dependencies: C++ attribute tables, target ABI, MS compatibility. Integration role: user-visible attribute probing contract for metaprogramming libraries. Risks: standard-attribute year values and ABI-conditioned support can change with implementation work. Study notes: `WINDOWS` vs `ITANIUM` differences for `no_unique_address` are the most integration-relevant.

## `sources/llvm-project/clang/test/Preprocessor/has_attribute_errors.cpp`
Purpose: parser-error coverage for malformed `__has_cpp_attribute`/`__has_attribute` usage, especially after macro expansion of `__clang__`. Important symbols/configuration: `__has_cpp_attribute(__clang__::fallthrough)`, truncated `clang::` examples. Dependencies: builtin-query argument parser and macro expansion. Integration role: ensures better failure modes for common misuse. Risks: error counts/order are brittle. Study notes: comments explain the subtle motivation: argument expansion now happens, changing old behavior.

## `sources/llvm-project/clang/test/Preprocessor/has_builtin_cpuid.c`
Purpose: checks target availability of CPU-detection builtins. Important symbols/configuration: `__builtin_cpu_is`, `__builtin_cpu_init`, `__builtin_cpu_supports` across ARM, X86, PPC, RISCV. Dependencies: target-specific builtin registration. Integration role: keeps portable runtime CPU-feature probing APIs consistent by target. Risks: builtin rollout to new architectures would require updates. Study notes: RISCV currently expects `cpu_init` and `cpu_supports` but not `cpu_is`.

## `sources/llvm-project/clang/test/Preprocessor/has_c_attribute.c`
Purpose: C-mode coverage for `__has_c_attribute`, including standard attributes, GNU/vendor namespaces, unsupported names, and macro-expanded scoped names. Important symbols/configuration: year values for `fallthrough`, `nodiscard`, `deprecated`, `maybe_unused`, plus `clang::annotate`. Dependencies: C23/C2x attribute table and query implementation. Integration role: portable C attribute probing. Risks: standards-year values are fixed ABI; vendor-support policy can change. Study notes: unlike C++, plain `clang::warn_unused_result` returns `0` here while `gnu::warn_unused_result` is supported.

## `sources/llvm-project/clang/test/Preprocessor/has_c_attribute.cpp`
Purpose: confirms `__has_c_attribute` is not available in C++ mode. Important symbols/configuration: expected undefined function-like macro errors. Dependencies: language-mode gating of builtin query macros. Integration role: prevents accidental cross-language exposure. Risks: low. Study notes: short negative coverage.

## `sources/llvm-project/clang/test/Preprocessor/has_c_attribute_errors.c`
Purpose: error-path test for malformed `__has_c_attribute` use. Important symbols/configuration: truncated `clang::` both in `#if` and as standalone expression. Dependencies: builtin-query parser. Integration role: user-facing diagnostics. Risks: low. Study notes: mirrors the C++ error file.

## `sources/llvm-project/clang/test/Preprocessor/has_include.c`
Purpose: very broad test of `__has_include` and `__has_include_next`: positive/negative cases, macro forms, misuse outside directives, malformed syntax, and line-spliced tokens. Important symbols/configuration: `MACRO1..MACRO7`, primary-source warnings for `__has_include_next`, many expected parser errors. Dependencies: header search plus builtin-query parser and conditional evaluation. Integration role: foundational feature-test API for header portability. Risks: large recovery surface; header-search semantics and warning policies are intertwined. Study notes: especially useful for seeing where macro expansion is and is not allowed around the builtin.

## `sources/llvm-project/clang/test/Preprocessor/hash_builtin.cpp`
Purpose: tests `__has_builtin` on AMDGCN versus SPIR-V AMDGCN-like targets for backend builtins. Important symbols/configuration: `__builtin_amdgcn_s_memtime`, `__builtin_amdgcn_mov_dpp8`. Dependencies: target builtin tables for different triples. Integration role: ensures builtin exposure follows actual target backend support, not just architecture family names. Risks: backend builtin enablement changes can shift expected results. Study notes: SPIR-V AMDGCN exposes more builtins here than raw gfx906.

## `sources/llvm-project/clang/test/Preprocessor/hash_line.c`
Purpose: checks whitespace insertion around raw `#` tokens in preprocessed output so they do not fuse with preceding tokens. Important symbols/configuration: `EMPTY`, `IDENTITY(X)`, lines `1`, `#`, `2`, `#`; minimized-whitespace mode collapses to `1#2#`. Dependencies: PP output formatter. Integration role: avoids producing accidentally re-preprocessable directives or different tokens. Risks: formatting-sensitive. Study notes: this is about token separation, not line markers.

## `sources/llvm-project/clang/test/Preprocessor/hash_space.c`
Purpose: ensures a space is emitted before `#` when macro expansion would otherwise produce `#define`-looking text. Important symbols/configuration: `#define HASH #`; output grep for `" #"` in `HASH define foo bar`. Dependencies: PP output formatter and macro expansion. Integration role: prevents subsequent `-fpreprocessed` runs from misinterpreting output as directives. Risks: low. Study notes: tiny but important source-to-source correctness test.

## `sources/llvm-project/clang/test/Preprocessor/header-search-crash.c`
Purpose: crash regression around headermap-based header search failure. Important symbols/configuration: writes `foo.hmap`, includes missing `MissingHeader.h`. Dependencies: `hmaptool`, header-map search, and diagnostic path. Integration role: ensures missing-header diagnostics do not crash when headermaps are involved. Risks: infrastructure-specific. Study notes: no positive include, only failure path.

## `sources/llvm-project/clang/test/Preprocessor/header-shadowing.c`
Purpose: tests `-Wshadow-header` diagnostics for duplicate headers, with exceptions for system headers and `#include_next`, plus MSVC-compat one-time behavior. Important symbols/configuration: split-file fixture with `include1/include2/system1/system2`, and separate MS-compat fixture `foo/t1.h -> bar/t2.h -> t3.h`. Dependencies: header search candidate enumeration and warning suppression rules. Integration role: user-facing include hygiene diagnostic. Risks: search-order logic and “warn once” behavior are easy to regress. Study notes: the included `#warning` lines act as ground truth for which file won.

## `sources/llvm-project/clang/test/Preprocessor/header_is_main_file.c`
Purpose: ensures a header compiled as the main file can still use `#include_next` and `__has_include_next` correctly. Important symbols/configuration: `-x c-header -ffreestanding`, `#pragma once`, `#include_next "stdint.h"`. Dependencies: header-search treatment of main-file-as-header. Integration role: important for PCH/header-unit-like workflows and standalone header validation. Risks: low. Study notes: proves “main file” status does not disable include-next semantics here.

## `sources/llvm-project/clang/test/Preprocessor/header_lookup1.c`
Purpose: simple include lookup smoke test. Important symbols/configuration: `#include <stddef.h>` and grep for `stddef.h.*3` in output. Dependencies: standard header search and preprocessor line markers. Integration role: infrastructure sanity. Risks: minimal. Study notes: effectively checks that included file shows up in PP output.

## `sources/llvm-project/clang/test/Preprocessor/headermap-rel.c`
Purpose: checks relative-path resolution through a headermap and framework path. Important symbols/configuration: generated `%t.hmap`, includes `"Foo.h"` twice, expects parsed output twice. Dependencies: headermap lookup and include caching/once semantics as defined by fixture. Integration role: guards headermap path handling. Risks: fixture-dependent; double include suggests no guard in mapped header. Study notes: verifies stable remapping rather than suppression.

## `sources/llvm-project/clang/test/Preprocessor/headermap-rel2.c`
Purpose: tests interaction of headermap search, `-iquote`, `-isystem`, and `-I` with quoted versus angled includes, and printed header tracing. Important symbols/configuration: `CC_PRINT_HEADERS=1`, includes `"someheader.h"` then `<someheader.h>` twice. Dependencies: headermap resolution and header trace output. Integration role: protects search-order behavior when project and system headers overlap. Risks: trace formatting/path separators can vary. Study notes: expected output shows quoted include resolves differently from angle includes.

## `sources/llvm-project/clang/test/Preprocessor/hexagon-predefines.c`
Purpose: exhaustive Hexagon predefined-macro test across CPU revisions, HVX configurations, OS triples, atomics, and interference-size macros. Important symbols/configuration: `__HEXAGON_ARCH__`, `__HEXAGON_V*__`, `__HVX_ARCH__`, `__HVX_LENGTH__`, `__HVXDBL__`, `__HVX_IEEE_FP__`, Linux/QURT/H2 identity macros, atomic lock-free macros, and `__GCC_CONSTRUCTIVE/DESTRUCTIVE_SIZE`. Dependencies: Hexagon target info, target features, and OS triple logic. Integration role: key ABI and feature-detection contract for Hexagon toolchains. Risks: broad surface and explicit default-HVX-length policies make this file sensitive to backend defaults. Study notes: read by subgroup: base CPU, HVX, OS, atomics, interference sizes.

## `sources/llvm-project/clang/test/Preprocessor/if_warning.c`
Purpose: checks diagnostics for undefined identifiers under `-Werror=undef`, `#elifdef` extension warnings, extra tokens after directives, and multichar constant warnings. Important symbols/configuration: `#if foo`, nested `#elifdef`, `#else 1`, and `'somesillylongthing'`. Dependencies: PP expression evaluator and directive parser. Integration role: stabilizes common warning/error behavior in conditional compilation. Risks: warning promotion and directive parsing recovery can shift outputs. Study notes: combines several unrelated diagnostic regressions in one file.

## `sources/llvm-project/clang/test/Preprocessor/ifdef-recover.c`
Purpose: recovery tests for malformed `#ifdef`, `defined`, unterminated macro invocation in `#if`, and bad `#elifdef` arguments. Important symbols/configuration: empty `#ifdef`, `#ifdef !`, macro `f(x)` with missing `)`, and missing/non-identifier after `#elifdef`. Dependencies: directive parser and macro invocation recovery. Integration role: keeps diagnostics precise in common typo cases. Risks: low. Study notes: includes both old and new directive forms.

## `sources/llvm-project/clang/test/Preprocessor/ignore-pragmas.c`
Purpose: ensures preprocessing-only modes ignore pragmas without diagnostics. Important symbols/configuration: known GCC pragmas, unknown pragma, runs through `-E`, `-Eonly`, `-M`, `-frewrite-includes`, `-dD`, `-dM`. Dependencies: pragma handling in non-semantic modes. Integration role: prevents preprocessing utilities from becoming pragma-sensitive. Risks: low. Study notes: this is about absence of diagnostics, not pragma semantics.

## `sources/llvm-project/clang/test/Preprocessor/import_self.c`
Purpose: verifies `#import` of the current file is idempotent and does not recurse/include twice. Important symbols/configuration: `#import <import_self.c>` then `BODY_OF_FILE`; grep count should be 1. Dependencies: Objective-C-style import-once tracking in preprocessor. Integration role: prevents self-import loops. Risks: low. Study notes: tiny but important for import guard semantics.

## `sources/llvm-project/clang/test/Preprocessor/include-cycle.c`
Purpose: ensures preprocessing terminates and errors cleanly on include cycles. Important symbols/configuration: includes `"cycle/a.h"` from Inputs. Dependencies: header include guard/cycle detection. Integration role: prevents infinite recursion in header search/preprocessing. Risks: limited output checking, but catches catastrophic behavior. Study notes: purely a termination regression.

## `sources/llvm-project/clang/test/Preprocessor/include-directive1.c`
Purpose: checks macro-expanded file names in `#include` directives and equivalent direct inclusion. Important symbols/configuration: `XX`, `FILE`, `#include XX FILE`, `#include FILE`, quoted include. Dependencies: directive macro expansion and header search. Integration role: standard include-macro behavior used in portable headers. Risks: low. Study notes: warning from fixture header is used as the success signal.

## `sources/llvm-project/clang/test/Preprocessor/include-directive2.c`
Purpose: tests angle/quoted include macro forms, extra-token warnings, empty filename rejection, and permissive trailing-empty-macro handling. Important symbols/configuration: `HEADER`, `EMPTY`, `FN limits.h>`, `#include <>`. Dependencies: include directive parser and macro expansion. Integration role: preserves standard include parsing quirks. Risks: directive lexing around macros is easy to regress. Study notes: comments call out PR3916 cases that should be accepted.

## `sources/llvm-project/clang/test/Preprocessor/include-directive3.c`
Purpose: smoke test for `-include` driver option. Important symbols/configuration: `%clang_cc1 -include %S/file_to_include.h`. Dependencies: driver/cc1 implicit include handling. Integration role: build-system-facing feature sanity. Risks: minimal. Study notes: success measured by fixture warning count.

## `sources/llvm-project/clang/test/Preprocessor/include-header-file-and-dir.c`
Purpose: verifies correct header is found when file and directory names overlap in include paths. Important symbols/configuration: includes `"file-and-dir/foo.h"` from staged `-I` paths; expects `included_foo_dot_h`. Dependencies: header search path resolution. Integration role: protects ambiguous path handling. Risks: low. Study notes: specifically about file-vs-directory ambiguity.

## `sources/llvm-project/clang/test/Preprocessor/include-header-missing-in-framework-with-headermap.c`
Purpose: tests diagnostics when a framework-like path is reached through a headermap but the requested header inside the framework is missing. Important symbols/configuration: `LATE_REMAPPING` and non-remapped modes; expects note saying header not found in framework loaded from path. Dependencies: framework header search and headermap remapping. Integration role: improves diagnostics for Apple framework lookup failures. Risks: search-order and diagnostic-note conditions are subtle. Study notes: comment explains difference between finding the framework before versus after remapping.

## `sources/llvm-project/clang/test/Preprocessor/include-header-missing-in-framework.c`
Purpose: similar framework-missing-header diagnostic test without headermaps, including typo-correction case. Important symbols/configuration: `<TestFramework/NotExistingHeader.h>` and malformed `<#TestFramework/...>`. Dependencies: framework search and typo-correction diagnostics. Integration role: ensures error notes stop at the first framework candidate rather than searching later duplicates. Risks: diagnostics policy-heavy. Study notes: note emission is intentionally suppressed for typo-corrected malformed include spelling.

## `sources/llvm-project/clang/test/Preprocessor/include-leading-nonalpha-no-suggest.c`
Purpose: ensures includes beginning with a nonalphabetic path do not trigger typo suggestions. Important symbols/configuration: `#include "/non_existing_file_to_include.h"`. Dependencies: include typo-correction heuristics. Integration role: prevents noisy or misleading suggestions. Risks: low. Study notes: pure diagnostic-quality regression.

## `sources/llvm-project/clang/test/Preprocessor/include-likely-typo.c`
Purpose: checks typo suggestion when user writes quotes inside angle brackets. Important symbols/configuration: `#include "<empty_file_to_include.h>"` should suggest `'empty_file_to_include.h'`. Dependencies: include typo-correction logic and MS compatibility path. Integration role: user-friendly diagnostics. Risks: low. Study notes: simple but high-polish behavior.

## `sources/llvm-project/clang/test/Preprocessor/include-macros.c`
Purpose: regression ensuring `-imacros` can undefine a command-line macro before main-file preprocessing. Important symbols/configuration: `-Dtest=FOO`, `-imacros %S/pr2086.h`, source text `HERE: test`. Dependencies: `-imacros` processing order relative to command-line `-D`. Integration role: important for build systems layering config headers over defines. Risks: low. Study notes: output remaining as `test` proves the undef happened.

## `sources/llvm-project/clang/test/Preprocessor/include-next.c`
Purpose: exercises `#include_next` in primary source and nested headers, including warnings and correctness of which `bar.h` is chosen. Important symbols/configuration: `TEST=1/2/3`, `foo.h`, `bar.h`, warning expectations for primary source and absolute/relative-found file. Dependencies: header search stack and include-next semantics. Integration role: protects a notoriously tricky directive used by wrapper headers. Risks: search-order behavior can regress with path canonicalization changes. Study notes: `TEST=3` covers file found relative to primary source or absolute path.

## `sources/llvm-project/clang/test/Preprocessor/include-nonalpha-no-crash.c`
Purpose: crash regression for non-file include operand `#include "./"`. Important symbols/configuration: expects file-not-found. Dependencies: include parser and filesystem lookup. Integration role: robustness against odd include strings. Risks: none beyond crash potential. Study notes: companion to no-suggest test.

## `sources/llvm-project/clang/test/Preprocessor/indent_macro.c`
Purpose: checks indentation of macro-expanded text placed on a new line in PP output. Important symbols/configuration: `#define BLAH  zzap` and indented invocation. Dependencies: output formatter preserving leading spaces before expansion. Integration role: source-to-source preprocessing formatting correctness. Risks: whitespace-sensitive. Study notes: one-line golden output.
