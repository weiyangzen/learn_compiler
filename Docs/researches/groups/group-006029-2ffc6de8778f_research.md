## `sources/llvm-project/clang/test/Preprocessor/riscv-cf-protection-branch.c`
Purpose: verifies RISC-V predefines for branch control-flow protection. It exercises `-fcf-protection=branch|full`, `-mcf-branch-label-scheme=unlabeled|func-sig`, RV32/RV64, and both experimental `zicfilp1p0` and non-`-march`/`-emit-llvm` driver paths. Important symbols are `__riscv_landing_pad` and `__riscv_landing_pad_unlabeled`, with negative checks for unlabeled/func-sig macros when prerequisites are absent. Dependency/integration is pure driver+preprocessor behavior checked through `FileCheck`; risk is matrix drift because many near-duplicate RUN lines encode subtle enablement rules.

## `sources/llvm-project/clang/test/Preprocessor/riscv-cf-protection-return.c`
Purpose: checks shadow-stack predefines for RISC-V return protection. It validates that `-fcf-protection=return|full` only defines `__riscv_shadow_stack` when experimental `zicfiss1p0` is enabled, and also confirms `__CET__` is not reused on RISC-V. Dependencies are target triple, `-march`, and experimental-extension gating. Study note: this is a negative-compatibility test as much as a positive one, guarding against x86-style macro leakage.

## `sources/llvm-project/clang/test/Preprocessor/riscv-cmodel.c`
Purpose: validates code-model macros exposed by the RISC-V frontend. It maps default/`small`/`medlow` to `__riscv_cmodel_medlow`, `medium`/`medany` to `__riscv_cmodel_medany`, and `large` on RV64 non-PIC to `__riscv_cmodel_large`. Integration role is ensuring driver `-mcmodel` normalization reaches predefines consistently. Risk: only large-model coverage is RV64+`-fno-pic`, so unsupported combinations are intentionally untested here.

## `sources/llvm-project/clang/test/Preprocessor/riscv-intrinsic-exts.c`
Purpose: tests “intrinsic support” macros that reflect header/toolchain capability rather than current `-march`. It includes multiple RISC-V intrinsic headers and checks `__riscv_intrinsic_*` macros such as `b`, `v`, Andes, SiFive, crypto, and `zihintntl`. Dependency is on headers plus `riscv-registered-target`, using `%clang_cc1` with a single target feature. Study note: unlike normal target-feature tests, these macros describe available intrinsic families, not active ISA enablement.

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-andes.c`
Purpose: covers Andes-specific target-feature predefines. It first proves absence on plain `rv32i`/`rv64i`, then checks versioned macros like `__riscv_xandesperf 5000000` for individually enabled vendor extensions. Integration role is frontend parsing of `-march` extension names into numeric version macros. Risk is vendor namespace churn; the test is simple but tied to exact spelling and encoded version values.

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-cv.c`
Purpose: validates Core-V extension predefines. It negative-checks plain targets, then positive-checks macros such as `__riscv_xcvalu`, `__riscv_xcvbi`, `__riscv_xcvbitmanip`, `__riscv_xcvmac`, `__riscv_xcvmem`, and `__riscv_xcvsimd`, all with value `1000000`. Dependency is only `-march` parsing across RV32/RV64. Study note: this is a narrow vendor-extension conformance slice, separate from intrinsic-header coverage.

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-sifive.c`
Purpose: checks SiFive and related vendor extension macros, including cache ops, vector crypto/FP helpers, and matrix/multimedia extensions. Important details are exact values (`1000000`, `6000`, `5000`, `2000`) and prerequisite combinations such as `xsfvfbfexp16e` requiring `zvfbfmin`, or `xsfmm*` requiring `zve32x`. Integration role is verifying dependency-aware ISA parsing, not just raw string acceptance. Risk is breadth: many vendor features are sampled here, so failures can come from extension dependency logic or version formatting.

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features-thead.c`
Purpose: validates T-Head vendor extension macros. It proves absence on base ISA and presence of `__riscv_xthead*` macros like `ba`, `bb`, `bs`, `cmo`, `condmov`, `fmemidx`, `mac`, `memidx`, `mempair`, `sync`, and `vdot`, all versioned `1000000`. Integration role is straightforward `-march` to predefine mapping. Risk is mainly namespace stability and exact version encoding.

## `sources/llvm-project/clang/test/Preprocessor/riscv-target-features.c`
Purpose: this is the main RISC-V predefine conformance matrix. It checks default absence for a very large set of base, standard, vector, crypto, supervisor, vendor, and experimental extensions; then positively checks enablement, aliases, implied macros, grouped macros (`zk`, `zkn`, `zks`, `zvkn`, `zvks`), ABI-dependent macros, vector metadata (`__riscv_v_elen`, `__riscv_v_min_vlen`), misalignment policy macros, and experimental gating via `-menable-experimental-extensions`. Dependencies are extensive: target triple, `-march`, `-mabi`, `-mcpu`, strict-align flags, and extension version syntax. Integration role is effectively a spec for Clang’s RISC-V predefine surface; risk is maintenance burden and overlapping semantics, but it is the authoritative regression net in this subset.

## `sources/llvm-project/clang/test/Preprocessor/sanitizer-predefines.c`
Purpose: verifies sanitizer predefines on AArch64 Linux. It checks `__SANITIZE_ADDRESS__`, `__SANITIZE_HWADDRESS__`, and `__SANITIZE_THREAD__` for address/kernel-address, hwaddress/kernel-hwaddress, and thread sanitizers. Dependency is on `-fsanitize=` mode selection through `%clang_cc1`. Study note: this is intentionally narrow and only covers preprocessor exposure, not instrumentation.

## `sources/llvm-project/clang/test/Preprocessor/skip-empty-lines.c`
Purpose: tests how the preprocessor emits or suppresses empty lines and line markers. It compares normal `-E`, `-P`, and `-fminimize-whitespace` behavior, especially the switch from newline padding to `#` line markers after many skipped lines. Important symbols are the `LINEMARKERS`, `COLSONLY`, `MINCOL`, and `MINWS` check modes. Risk: whitespace-sensitive tests are fragile by design but valuable for output-format stability.

## `sources/llvm-project/clang/test/Preprocessor/skipping_unclean.c`
Purpose: checks that skipping an inactive `#if 0` block remains robust even with malformed-looking directive text created by line splicing (`#\ else`). The only expected surviving token is `bark`. Integration role is guarding the lexer/preprocessor’s skipped-range handling. Study note: tiny test, but it targets a classic control-flow bug class in conditional skipping.

## `sources/llvm-project/clang/test/Preprocessor/static_assert-already-defined.c`
Purpose: ensures Clang does not auto-inject a `static_assert` macro in MS-compatibility C mode when one already exists. It tests both definition orders around a separately defined `assert` macro, with and without `-fms-compatibility`. Integration role is compatibility hygiene for Clang’s Microsoft emulation. Risk is silent macro redefinition if this behavior regresses.

## `sources/llvm-project/clang/test/Preprocessor/stdc-ms-extension.cpp`
Purpose: checks `/Zc:__STDC__` handling in `clang_cl`. In C mode it should define `__STDC__`, while in C++ mode it should never do so and should diagnose the option as unused. Dependencies are `clang_cl`, `/TC`, and `/Zc:__STDC__`. Study note: this test captures an MSVC-driver policy difference, not generic frontend behavior.

## `sources/llvm-project/clang/test/Preprocessor/stdint.c`
Purpose: exhaustively validates freestanding `<stdint.h>` typedefs, limits, and literal macros across many targets. It checks width-specific typedef selection, `intptr_t`/`intmax_t` families, numeric limit macro spelling and suffixes, `WCHAR_*`/`WINT_*`, and the `*_C()` construction logic, including a macro-pasting regression case and suffix-macro poisoning. Dependencies are target-specific builtin type macros plus the system-provided freestanding `stdint.h` logic visible through preprocessing. Integration role is ABI-critical: this file protects cross-target integer model correctness and token-pasting behavior; risk is high because even small type/suffix regressions can break headers or ABI assumptions.

## `sources/llvm-project/clang/test/Preprocessor/stringize_misc.c`
Purpose: exercises stringization semantics and macro argument parsing corner cases. It covers commas inside parentheses/braces, unusual tokens like `<` and `[`, empty-like tuples, and demonstrates that only true argument separators split parameters. It also includes an expected diagnostic for invalid `#` use not followed by a macro parameter. Study note: useful for understanding tokenization boundaries before stringization.

## `sources/llvm-project/clang/test/Preprocessor/stringize_skipped.c`
Purpose: confirms the preprocessor emits the correct error for bad stringization syntax (`#B`) and that parser noise does not obscure it. Integration role is diagnostic ownership: the PP should be the component reporting the issue. Risk is minimal, but it guards error-quality regressions.

## `sources/llvm-project/clang/test/Preprocessor/stringize_space.c`
Purpose: checks whitespace normalization in stringized macro arguments and interaction with `-fminimize-whitespace`. It validates empty arguments, multiline arguments, nested stringize-via-expansion, and token pasting before stringization. Important symbols are macros `A`, `t`, `str`, `f`, and `paste`. Study note: this file encodes both semantic expectations and exact output-shape rules.

## `sources/llvm-project/clang/test/Preprocessor/suggest-typoed-directive.S`
Purpose: verifies that assembler preprocessing mode does not diagnose typo-like directives inside inactive blocks. It uses intentionally misspelled directives under `#ifdef UNDEFINED` and expects no diagnostics. Integration role is suppressing over-eager typo suggestions in assembly/preprocessor contexts. Risk is false-positive diagnostics if skipped-block logic or assembly-mode heuristics change.

## `sources/llvm-project/clang/test/Preprocessor/suggest-typoed-directive.c`
Purpose: checks typo suggestion diagnostics for invalid preprocessing directives in C and C++23/C2x contexts, including fix-it ranges. It distinguishes older modes from modes supporting `#elifdef`/`#elifndef`, so some spellings are only suggested in newer standards. Dependencies are `-verify`, standard mode, and parseable fix-its. Integration role is diagnostic UX; risk is mostly wording/range churn rather than semantic breakage.

## `sources/llvm-project/clang/test/Preprocessor/sycl-macro.cpp`
Purpose: validates SYCL-related predefines. It distinguishes device vs host compilation through `__SYCL_DEVICE_ONLY__` and checks language-version macros: `CL_SYCL_LANGUAGE_VERSION 121` for 1.2.1/2017 and `SYCL_LANGUAGE_VERSION 202012` for 2020/default host/device 2020 behavior. Integration role is exposing the SYCL dialect level to headers and user code. Study note: default behavior is intentionally asymmetric between host/device-only macros and language-version macros.

## `sources/llvm-project/clang/test/Preprocessor/sysroot-prefix.c`
Purpose: tests how `=`-prefixed include paths are expanded relative to the current sysroot. It covers `-I`, `-isystem`, `-iquote`, `-idirafter`, repeated `-isysroot`, interleaving with `-iwithsysroot`, and empty `-I` diagnostics. Important behavior is visible only through verbose “ignoring nonexistent directory” output. Integration role is driver/include-path plumbing; risk is platform-sensitive path handling and ordering bugs.

## `sources/llvm-project/clang/test/Preprocessor/systemz_asm_flag_output.c`
Purpose: verifies that SystemZ exposes `__GCC_ASM_FLAG_OUTPUTS__`. It runs on both `systemz` and `s390x` spellings. Integration role is target capability exposure for inline asm constraints. Study note: tiny target-feature macro test, analogous to x86’s version below.

## `sources/llvm-project/clang/test/Preprocessor/time64.c`
Purpose: checks automatic `_FILE_OFFSET_BITS` and `_TIME_BITS` predefines for Linux `t64` triples. Plain GNU/EABI triples should not define them; `gnut64`/`gnueabit64`/`gnueabihft64` should define both as `64`. Dependency is solely target triple parsing. Integration role is libc/ABI coordination through target naming.

## `sources/llvm-project/clang/test/Preprocessor/traditional-cpp.c`
Purpose: documents and tests Clang’s intentionally limited `-traditional-cpp` mode. It covers comment stripping, C vs C++ `//` handling, preservation of tabs/trailing space, directive recognition, skipped `#if 0` blocks, URL preservation, and the fact that `#`/`##` inside macro bodies are not given modern stringify/paste semantics. Integration role is compatibility for using the preprocessor on non-C source-like input. Risks are explicit in `FIXME` comments: first-column directive rules and macro whitespace preservation are known incomplete behaviors.

## `sources/llvm-project/clang/test/Preprocessor/ucn-allowed-chars.c`
Purpose: validates which universal character names are permitted in identifiers across C99, C11, C23, C++03, and C++11. It distinguishes allowed continuation vs initial characters and hard-errors for control chars, surrogates, and banned ASCII-via-UCN cases like `\u0024`. Dependencies are standard mode and compatibility warnings. Study note: this is primarily a standards-conformance/diagnostics matrix, not a macro-expansion test.

## `sources/llvm-project/clang/test/Preprocessor/ucn-pp-identifier.c`
Purpose: tests UCN handling specifically in preprocessor identifiers and expressions. It covers defining and probing macros with UCN names, incomplete escapes, disallowed UCNs, C++23 delimited forms (`\u{...}`, `\N{...}`), token pasting, line splicing producing UCNs, trigraph interaction, and diagnostic notes like suggesting `\u` instead of `\U`. Integration role is deep lexer/preprocessor conformance. Risk is high complexity: many cases rely on phase-ordering and diagnostics rather than simple semantic success.

## `sources/llvm-project/clang/test/Preprocessor/undef-error.c`
Purpose: confirms `#undef` rejects trailing tokens under pedantic errors. The case `#undef a b` should emit “extra tokens at end of #undef directive”. Integration role is basic directive syntax enforcement. Study note: minimal regression test for directive parsing.

## `sources/llvm-project/clang/test/Preprocessor/undef-x86.c`
Purpose: ensures users can `#undef` target predefined x86 macros without warnings. It covers common 32-bit and 64-bit spellings like `__i386__`, `i386`, `__amd64__`, and `__x86_64__`. Integration role is compatibility with codebases that sanitize builtin macro namespaces. Risk is low but user-visible if warnings reappear.

## `sources/llvm-project/clang/test/Preprocessor/unterminated.c`
Purpose: checks diagnostic emission for an unterminated conditional directive. The file ends inside `#ifdef FOO`, expecting the PP error. Integration role is EOF error handling in conditional state tracking. Study note: another minimal parser-state regression guard.

## `sources/llvm-project/clang/test/Preprocessor/unwind-tables.c`
Purpose: verifies when `__GCC_HAVE_DWARF2_CFI_ASM` is predefined. It should be absent on Windows or when async unwind tables / dwarf2 CFI asm support are disabled, and present on supported non-Windows or explicitly enabled cases. Dependencies include target, `-funwind-tables`, `-fno-asynchronous-unwind-tables`, `-fexceptions`, `-g`, and `-fdwarf2-cfi-asm`. Integration role is exposing unwind-assembly capability to headers or inline asm code.

## `sources/llvm-project/clang/test/Preprocessor/user_defined_system_framework.c`
Purpose: checks that a framework found via `-F %S/Inputs` is treated as a system header. The test includes `<TestFramework/TestFramework.h>` under `-Wsign-conversion` and expects no diagnostics. Dependency is on the test framework header in Inputs. Integration role is header-search classification and warning suppression.

## `sources/llvm-project/clang/test/Preprocessor/utf8-allowed-chars.c`
Purpose: mirrors the UCN identifier-allowance test but with literal UTF-8 source characters. It checks allowed continuation and initial characters across C99/C11 and C++03/C++11, plus diagnostics for disallowed characters and decomposed combining marks. Integration role is lexer acceptance of UTF-8 identifiers rather than escaped UCNs. Risk is encoding-sensitive, but the file explicitly depends on preserved Unicode content.

## `sources/llvm-project/clang/test/Preprocessor/warn-disabled-macro-expansion.c`
Purpose: tests `-Wdisabled-macro-expansion` for recursive/self-referential macros. It distinguishes harmless forms like `p` or `(z)(x)` from warning-worthy expansions such as mutual recursion, function-like recursion through expansion, and macro-as-argument recursion. Important symbols are `a/b`, `g`, `h/i`, `c`, `y`, and `z`. Study note: this is about warning policy, not whether expansion terminates via standard macro disabling rules.

## `sources/llvm-project/clang/test/Preprocessor/warn-macro-undef-true.c`
Purpose: checks `-Wundef-true` behavior around `true` before C23, after explicit definition, after `#undef`, and when `true` expands to itself. It also proves `#pragma clang diagnostic warning "-Wundef"` can override the specialized warning mode. Integration role is standard-version-sensitive PP diagnostics. Risk is subtle because C23 changes the language expectation.

## `sources/llvm-project/clang/test/Preprocessor/warn-macro-undef.c`
Purpose: validates generic `-Wundef` and prefix-filtered `-Wundef-prefix=` diagnostics, including escalation to errors and pragma override behavior. It shows which undefined identifiers should warn based on full `-Wundef` vs prefix matching (`A`, `BC`). Integration role is configurable diagnostic filtering in `#if` expressions. Study note: the matrix is mostly about policy precedence, not macro semantics.

## `sources/llvm-project/clang/test/Preprocessor/warn-macro-unused.c`
Purpose: checks `-Wunused-macros` accounting. It includes a header macro, synthesizes a fake-header macro via `#line`, defines and uses a local macro, and ensures only the truly unused local definition warns. Dependency is on `warn-macro-unused.h` and source-location handling. Integration role is warning attribution across real vs fake/system-like header boundaries.

## `sources/llvm-project/clang/test/Preprocessor/warn-macro-unused.h`
Purpose: provides `unused_from_header` for the unused-macro test. Its role is purely as included input to verify that later `#undef` of a header macro does not trigger a warning. No standalone risks beyond coupling to the parent test.

## `sources/llvm-project/clang/test/Preprocessor/warning_tests.c`
Purpose: exercises `__has_warning`. It checks availability, string-literal requirements, invalid flag behavior, missing parentheses, non-expansion of direct macro arguments, and successful deferred expansion through a wrapper macro. Integration role is compile-time feature probing for diagnostics. Study note: this test is as much about syntax and macro-expansion phase rules as about warning existence.

## `sources/llvm-project/clang/test/Preprocessor/wasm-target-features.c`
Purpose: validates WebAssembly target-feature macros for individual `-m*` toggles and `-mcpu=` presets. It checks positive macros like `__wasm_atomics__`, `__wasm_simd128__`, `__wasm_bulk_memory__`, etc., as well as absence for `mvp`, partial defaults for `generic`, broad enablement for `bleeding-edge`, and opt-out with `-mno-simd128`. Integration role is target-feature propagation from driver/CPU model to predefines. Risk is preset drift: CPU feature bundles must stay synchronized with macro emission.

## `sources/llvm-project/clang/test/Preprocessor/wchar_t.c`
Purpose: verifies target-specific builtin `wchar_t` predefines: `__WCHAR_TYPE__`, `__WCHAR_MAX__`, and `__WCHAR_UNSIGNED__`. It covers Solaris, AVR, multiple ARM/AArch64 ABIs, z/OS, XCore, Windows/MSVC/Cygwin/PS4, Darwin, and Windows ISO10646-like overrides. Integration role is ABI surface correctness for a fundamental language type. Risk is high ABI sensitivity, though each case is a simple macro check.

## `sources/llvm-project/clang/test/Preprocessor/whitespace-ms-extensions.c`
Purpose: checks that `__pragma` in macro expansion stays textual without `-fms-extensions` but becomes a real `#pragma` line with a newline when MS extensions are enabled. Important symbol is macro `MACRO`, whose expansion shape is whitespace-sensitive. Integration role is Microsoft-compatibility preprocessing. Study note: newline preservation after synthetic pragmas is the key behavior under test.

## `sources/llvm-project/clang/test/Preprocessor/woa-defaults.c`
Purpose: validates default predefined macros for Windows on ARM (`armv7-windows`). It checks Microsoft-style macros (`_M_ARM`, `_M_THUMB`, `_M_ARM_FP`, `_WIN32`), ABI/layout macros (`__ARM_PCS`, `__SIZEOF_*`, pointer types), absence of unrelated macros, and `_CHAR_UNSIGNED` only under `-fno-signed-char`. Integration role is target-default ABI and compatibility surface for WoA. Risk is mismatch between frontend defaults and MSVC-compatible expectations.

## `sources/llvm-project/clang/test/Preprocessor/woa-wchar_t.c`
Purpose: confirms WoA uses `unsigned short` for `__WCHAR_TYPE__`. It is a narrow companion to the broader WoA defaults test. Integration role is Windows ARM ABI conformance for wide characters.

## `sources/llvm-project/clang/test/Preprocessor/x86_amx_target_features.c`
Purpose: tests x86 AMX predefines. It ensures `-mamx-tile`, `-mamx-bf16`, and `-mamx-int8` define `__AMX_TILE__`, `__AMX_BF16__`, and `__AMX_INT8__` appropriately, and that disabling tile suppresses dependent BF16/INT8 macros. Integration role is dependency-aware target-feature exposure. Study note: this file makes the implication “BF16/INT8 require TILE” explicit.

## `sources/llvm-project/clang/test/Preprocessor/x86_asm_flag_output.c`
Purpose: verifies x86/i386 and x86_64 define `__GCC_ASM_FLAG_OUTPUTS__`. Integration role is exposing inline-asm flag-output capability to source. It is a direct counterpart to the SystemZ version.

## `sources/llvm-project/clang/test/Preprocessor/x86_seg_fs_gs.c`
Purpose: checks x86 segment-address-space predefines. It validates `__SEG_FS`, `__SEG_GS`, and the convenience macros `__seg_fs` / `__seg_gs` mapping to `address_space(257)` and `address_space(256)`. Integration role is ABI/tooling support for segmented pointer qualifiers on x86. Risk is low but the numeric address spaces are target-contract details worth locking down.
