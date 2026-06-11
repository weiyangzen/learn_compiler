## `sources/llvm-project/clang/test/Driver/avr-ld.c`
- Purpose: exhaustive AVR linker-driver matrix for `-mmcu`, `-mrelax`, `-fuse-ld`, LTO, and relocatable `-r` behavior.
- Key coverage: checks MCU-to-linker-mode mapping (`-mavr2`, `-mavr25`, `-mavr5`, `-mavrtiny`, `-mavrxmega*`), per-MCU `--defsym=__DATA_REGION_ORIGIN__=...`, `-l<mmcu>` library selection, and `lld` script selection via `-T`.
- Dependencies/integration: uses `%clang -###`, `FileCheck`, and `%S/Inputs/basic_avr_tree`; it is effectively the external contract for AVR linker argument synthesis.
- Risks/study notes: very order-sensitive; the `-r` cases intentionally suppress default libs and GC flags. One visible risk is the `LINLC-NOT` typo, which appears to leave one intended negative `--relax` check inactive.

## `sources/llvm-project/clang/test/Driver/avr-link-nostdlib-nodefaultlibs.c`
- Purpose: smoke test that AVR driver flow still works with `-nostdlib` and `-nodefaultlibs`.
- Key coverage: only requires successful `-###` compilation for `int main()`.
- Dependencies/integration: `%clang`, `-save-temps`, `-mmcu=atmega328`, `FileCheck`.
- Risks/study notes: this does not validate exact linker args, only that suppressing default runtime libraries does not break the pipeline.

## `sources/llvm-project/clang/test/Driver/avr-mmcu.c`
- Purpose: verifies `-mmcu` propagation into compile and assemble phases.
- Key coverage: `-target-cpu <mcu>` must appear in both `-cc1` and `-cc1as`; invalid `-mmcu=attiny11` is rejected for C/C++ input.
- Dependencies/integration: `%clang -### -save-temps`, many AVR MCU spellings, `FileCheck` prefixes `CHECK0..CHECKi`.
- Risks/study notes: this is compile/asm-only coverage; linker-side MCU consequences are covered elsewhere.

## `sources/llvm-project/clang/test/Driver/avr-toolchain.c`
- Purpose: broad AVR toolchain discovery and warning-policy test.
- Key coverage: sysroot include discovery, default `-fno-use-init-array` / `-fno-use-cxa-atexit`, `-nostdinc`/`-nostdlibinc`, missing-`-mmcu` warnings, `-fuse-ld` validation, `ld.lld` vs `avr-ld`, `-T`, and `rtlib=libgcc` vs `compiler-rt`.
- Dependencies/integration: multiple synthetic sysroots/resource dirs under `Inputs`, plus `%clang -###` and `FileCheck`.
- Risks/study notes: warning text and path layout are pinned closely; this file is a high-value contract for AVR sysroot and runtime selection behavior.

## `sources/llvm-project/clang/test/Driver/baremetal-ld.c`
- Purpose: checks LTO plugin option forwarding for a generic bare-metal target.
- Key coverage: without LTO, no `-plugin-opt=mcpu`; with `-flto -O3`, linker gets `-plugin-opt=mcpu=cortex-m4` and `-plugin-opt=O3`.
- Dependencies/integration: `%clang -###`, `--target=armv7-unknown-none-eabi`, `-fuse-ld=ld`, `FileCheck`.
- Risks/study notes: narrow test, but important because plugin option omission changes LTO codegen defaults.

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-custom-error.yaml`
- Purpose: self-contained multilib config plus driver tests for explicit error variants.
- Key coverage: `MultilibVersion`, `Variants` with `Dir` and `Error`, and a `Mappings` regex that normalizes `+mve`; `mve-softfloat` is intentionally rejected.
- Dependencies/integration: exercised through `--multi-lib-config=%s`, `-print-multi-directory`, and `-print-multi-lib`.
- Risks/study notes: regex-based flag normalization is the core behavior; small canonicalization changes can redirect or suppress the intended error path.

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-custom-flags-parsing.yaml`
- Purpose: parser validation for the custom `Flags` schema in multilib YAML.
- Key coverage: split-file generates good and bad configs; failures cover missing flag name, missing values, missing default, missing value name, and duplicate value names. Optional `MacroDefines` is also exercised.
- Dependencies/integration: `%clang --multi-lib-config=... -###`, `split-file`, `FileCheck`.
- Risks/study notes: this is schema coverage, not selection semantics; exact diagnostics are intentionally part of the input format contract.

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-custom-flags.yaml`
- Purpose: functional test for custom multilib flag selection and macro defines.
- Key coverage: `Groups` with `Type: Exclusive`, two `Variants` keyed by `-fmultilib-flag=*`, and `Flags` definitions for `multithreading` and `io` with `MacroDefines`.
- Dependencies/integration: affects include/lib search roots, `-print-multi-lib`, and emitted `-D` macros in `-cc1`.
- Risks/study notes: default-value behavior is important here; unsupported custom flag values must diagnose cleanly and suggest valid alternatives.

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-exclusive-group.yaml`
- Purpose: tests exclusive-group resolution when multiple variants match.
- Key coverage: non-exclusive variants always layer, variants in different exclusive groups both survive, and only the last match within one shared exclusive group is selected.
- Dependencies/integration: `Groups`, `Variants`, and a `Mappings` rule that causes several target spellings to co-match.
- Risks/study notes: ordering is semantically meaningful; changing “last wins” behavior would alter the include path stack this file expects.

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-group-error.yaml`
- Purpose: negative coverage for invalid multilib group definitions.
- Key coverage: invalid enum value `Type: Nonsense` and a variant referencing undefined group `nonexistent_group_name`.
- Dependencies/integration: `%clang --multi-lib-config=%s ...`, `FileCheck` on stderr.
- Risks/study notes: tiny file, but it defines two separate parser/validator guarantees.

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-layered.yaml`
- Purpose: demonstrates layered multilib selection, not single-best selection.
- Key coverage: `softfp` maps to `soft`, so both `softfp` and `soft` include/lib roots appear. `-print-multi-directory` prints both.
- Dependencies/integration: `Variants` for `-mfloat-abi=soft` and `softfp`, plus a `Mappings` rule.
- Risks/study notes: useful study case for “more than one multilib can match”; this is different from the last-wins model in simpler configs.

## `sources/llvm-project/clang/test/Driver/baremetal-multilib.yaml`
- Purpose: reference multilib spec for generic bare-metal targets.
- Key coverage: `Variants` span Arm/thumb FP/no-FP/MVE layouts; `Mappings` fold newer architecture versions, MVE, and FPU supersets into compatible library flags.
- Dependencies/integration: drives include/lib search, `-print-multi-directory`, `-print-multi-lib`, and no-match warnings.
- Risks/study notes: the regex mappings encode ABI compatibility policy, so this file is effectively a configuration-level compatibility table.

## `sources/llvm-project/clang/test/Driver/baremetal-sysroot.cpp`
- Purpose: verifies default sysroot discovery relative to the installed clang binary.
- Key coverage: a symlinked `clang` under `baremetal_default_sysroot/bin` must find `lib/clang-runtimes/armv6m-none-eabi` includes and libs when `--sysroot=` is empty.
- Dependencies/integration: filesystem setup with `mkdir`/`ln -s`, then `%clang -###`.
- Risks/study notes: path/symlink resolution is the key contract; only the C++ default runtime path is checked.

## `sources/llvm-project/clang/test/Driver/baremetal-undefined-symbols.c`
- Purpose: checks linker argument ordering around `-T`, `-u`, and `--defsym`.
- Key coverage: across AArch64, Arm, and RISC-V bare-metal triples, `-T a.lds` and `-u foo` must precede `--defsym=FOO=10`.
- Dependencies/integration: `%clang -###`, `--gcc-toolchain=`, `-Xlinker`, `FileCheck`.
- Risks/study notes: narrow but ABI-relevant because some linkers are sensitive to script and undefined-symbol ordering.

## `sources/llvm-project/clang/test/Driver/baremetal.cpp`
- Purpose: large regression suite for bare-metal driver behavior across Arm, AArch64, RISC-V, PPC, and x86 ELF.
- Key coverage: sysroot/runtime include discovery, linker emulation and endianness flags, default C++ library choice, `-nostdlib`/`-nodefaultlibs`/`-nolibc`, `rtlib` selection, profile runtime injection, RISC-V multilib directory selection from `-march/-mabi`, and no-host-include guarantees.
- Dependencies/integration: many synthetic sysroots/resource dirs, `llvm-profdata`, `llvm-ar`, and `FileCheck`.
- Risks/study notes: this file pins a lot of command ordering and path synthesis. It is one of the main external contracts for generic bare-metal toolchains.

## `sources/llvm-project/clang/test/Driver/basic-block-address-map.c`
- Purpose: target gating for `-fbasic-block-address-map`.
- Key coverage: accepted on x86_64, aarch64, MSVC, and MinGW; removed by `-fno-basic-block-address-map`; rejected on Apple Darwin.
- Dependencies/integration: `%clang -###` and one `not %clang -c` runtime rejection.
- Risks/study notes: support matrix is explicit; backend capability changes will need test updates.

## `sources/llvm-project/clang/test/Driver/biarch.c`
- Purpose: verifies `-m32/-m64` triple rewriting for NetBSD biarch targets.
- Key coverage: x86, SPARC, MIPS family remaps; ARMv6 NetBSD default CPU/triple; sparcel linker gets `-EL`.
- Dependencies/integration: `%clang -###`, `FileCheck`.
- Risks/study notes: combines compile-triple and linker-endianness checks, so canonicalization changes can have wide fallout.

## `sources/llvm-project/clang/test/Driver/bindings.c`
- Purpose: exercises `-ccc-print-bindings` job graph reporting.
- Key coverage: basic compile/assemble/link chain, syntax-only short-circuit, Darwin tool bindings, and GNU/Darwin static library tool selection.
- Dependencies/integration: driver action graph only; it checks tool-class names like `GNU::Assembler`, `darwin::Linker`, `GNU::StaticLibTool`.
- Risks/study notes: structural test rather than flag test; tool name or pipeline refactors will break it even if behavior stays equivalent.

## `sources/llvm-project/clang/test/Driver/call-graph-section.c`
- Purpose: plumbing test for `-fexperimental-call-graph-section`.
- Key coverage: flag present when enabled and absent when later disabled.
- Dependencies/integration: `%clang -###`, `FileCheck`.
- Risks/study notes: no backend validation, only command-line forwarding.

## `sources/llvm-project/clang/test/Driver/caret-diagnostics-max-lines.cpp`
- Purpose: forwards `-fcaret-diagnostics-max-lines=2`.
- Key coverage: exact cc1 flag spelling.
- Dependencies/integration: `%clang -###`, `FileCheck`.
- Risks/study notes: minimal option-plumbing check.

## `sources/llvm-project/clang/test/Driver/cc-log-diagnostics.c`
- Purpose: validates environment-driven diagnostic logging format.
- Key coverage: `CC_LOG_DIAGNOSTICS` and `CC_LOG_DIAGNOSTICS_FILE` produce a plist-like log containing main file, debug flags, and two warnings. The source’s lone `int;` is the second warning trigger.
- Dependencies/integration: environment variables plus `%clang -fsyntax-only`.
- Risks/study notes: output schema and diagnostic wording are tightly pinned.

## `sources/llvm-project/clang/test/Driver/cc-print-options.c`
- Purpose: checks `CC_PRINT_OPTIONS` logging.
- Key coverage: both normal compile and `-fdriver-only` must emit a log containing `[Logging clang options]` and a `-cc1` line.
- Dependencies/integration: environment variables `CC_PRINT_OPTIONS{,_FILE}`.
- Risks/study notes: shallow test; it does not verify completeness of logged options.

## `sources/llvm-project/clang/test/Driver/cc-print-proc-stat.c`
- Purpose: validates process-stat reporting hooks.
- Key coverage: CSV file output through `CC_PRINT_PROC_STAT_FILE` and human-readable stdout output with total/user/memory stats.
- Dependencies/integration: environment variable `CC_PRINT_PROC_STAT`, `%clang -no-canonical-prefixes`.
- Risks/study notes: regexes ignore actual numbers, so only format and presence are covered.

## `sources/llvm-project/clang/test/Driver/cc1-response-files.c`
- Purpose: smoke test for cc1 response-file handling.
- Key coverage: `%clang @... -fsyntax-only -disable-llvm-passes` must succeed on a trivial `main`.
- Dependencies/integration: `Inputs/cc1-response.txt`.
- Risks/study notes: non-failure only; there is no explicit assertion on which options were expanded.

## `sources/llvm-project/clang/test/Driver/cc1-spawnprocess.c`
- Purpose: defines when integrated cc1 runs in-process.
- Key coverage: `-fintegrated-cc1` vs `-fno-integrated-cc1`, `clang_cl` parity, `CCC_OVERRIDE_OPTIONS`, single-job vs multi-job heuristics, and cc1as support.
- Dependencies/integration: checks for the `(in-process)` marker in `-###` output.
- Risks/study notes: this locks policy, not just mechanics; job-count changes can flip these expectations.

## `sources/llvm-project/clang/test/Driver/ccc-as-cpp.c`
- Purpose: regression for cpp-mode handling of linker inputs.
- Key coverage: `%clang_cpp -lfoo -M` warns that linker input is unused instead of crashing.
- Dependencies/integration: preprocessor driver mode only.
- Risks/study notes: very small test, but it protects an old crash path.

## `sources/llvm-project/clang/test/Driver/ccc-host-triple-no-integrated-as.c`
- Purpose: ensures `-no-integrated-as` works for Mach-O Win32 host triples.
- Key coverage: `-cc1` still runs, no `-cc1as` job appears, and correct `-arch` is passed for i386/x86_64.
- Dependencies/integration: `%clang -### -c -target *-pc-win32-macho`.
- Risks/study notes: corner-case host/target combination.

## `sources/llvm-project/clang/test/Driver/cf-runtime-abi.c`
- Purpose: validates `-fcf-runtime-abi=` forwarding and validation.
- Key coverage: accepted values `objc`, `swift`, `swift-5.0`, `swift-4.2`, `swift-4.1`; no flag by default; invalid values get a constrained error message.
- Dependencies/integration: multiple targets, `%clang -###`.
- Risks/study notes: accepted spellings and error text are exposed as a stable user interface here.

## `sources/llvm-project/clang/test/Driver/check-no-multlib-warning.c`
- Purpose: checks warning policy when a GCC toolchain has no encoded multilib structure.
- Key coverage: Arm/AArch64 should warn; RISC-V should not.
- Dependencies/integration: `%clang --gcc-toolchain=<Inputs tree> -###`.
- Risks/study notes: diagnostic scope across architectures is the contract; this does not validate actual multilib selection.

## `sources/llvm-project/clang/test/Driver/check-time-trace-ParseDeclarationOrFunctionDefinition.cpp`
- Purpose: validates frontend time-trace event naming and details.
- Key symbols: template `foo(T)` and function `bar()`; trace must contain `ParseDeclarationOrFunctionDefinition` and `ParseFunctionDefinition` entries with source/file detail.
- Dependencies/integration: `-ftime-trace`, JSON normalization through Python, `FileCheck`.
- Risks/study notes: event names and detail strings are pinned; parser instrumentation changes will hit this quickly.

## `sources/llvm-project/clang/test/Driver/cl-cc-flags.c`
- Purpose: maps clang-cl calling-convention flags to cc1.
- Key coverage: `/Gd`, `/Gr`, `/Gz`, `/Gv`, `/Gregcall`, `/Gregcall4`, last-one-wins ordering, and “ignored without warning” cases on unsupported targets.
- Dependencies/integration: `%clang_cl -### -- %s`.
- Risks/study notes: target gating is part of the behavior, not an incidental detail.

## `sources/llvm-project/clang/test/Driver/cl-delayed-template-parsing-cxx20.cpp`
- Purpose: covers the C++20 default change for delayed template parsing in clang-cl.
- Key coverage: pre-C++20 defaults to `-fdelayed-template-parsing`; `/std:c++20` disables it; explicitly forcing it in C++20 emits a deprecation warning.
- Dependencies/integration: `%clang_cl -###`.
- Risks/study notes: this is a language-mode policy test and likely to be touched by compatibility work.

## `sources/llvm-project/clang/test/Driver/cl-diagnostics.c`
- Purpose: checks clang-cl diagnostic presentation modes.
- Key coverage: `/diagnostics:classic|column|caret` map to caret/column suppression flags, and runtime output formatting differs on a `#error "asdf"` line.
- Dependencies/integration: `%clang_cl`, `-fms-compatibility-version=19`, `FileCheck`.
- Risks/study notes: exact source-location formatting is intentionally frozen here.

## `sources/llvm-project/clang/test/Driver/cl-eh.cpp`
- Purpose: validates `/EH` parsing and exception flag emission.
- Key coverage: `/EHsc`, `/EHs-c-`, `/EHs- /EHc-`, `/EHs`, `/EHsa`, `/EHa /EHc`, and invalid `/EHinvalid`.
- Dependencies/integration: `%clang_cl /c -###`.
- Risks/study notes: order-dependent combinations matter; the file documents those precedence rules.

## `sources/llvm-project/clang/test/Driver/cl-idl.cpp`
- Purpose: keeps clang-cl `/E` compatible with `midl` expectations for unknown file extensions.
- Key coverage: plain `.cpp` and copied `.idl` input both preprocess as C++, exposing `struct IsCPlusPlus`.
- Dependencies/integration: `%clang_cl /E`.
- Risks/study notes: specific to preprocess mode; it does not prove full compilation mode behavior for `.idl`.

## `sources/llvm-project/clang/test/Driver/cl-include.c`
- Purpose: exercises clang-cl include-path construction and suppression rules.
- Key coverage: builtin resource includes, `%INCLUDE%` and `%EXTERNAL_INCLUDE%`, `-nostdinc`, `/X`, `/winsysroot`, `/external:env:`, and `/winsdkversion`.
- Dependencies/integration: environment variables plus `%clang_cl -###`.
- Risks/study notes: precedence between builtin, user, and external paths is a visible compatibility contract.

## `sources/llvm-project/clang/test/Driver/cl-inputs.c`
- Purpose: validates clang-cl input classification.
- Key coverage: `/TC` and `/TP`, per-file `/Tc` and `/Tp`, override warnings, stdin restrictions, `.lib` lookup via `LIB`, and linker-input preservation even when files are absent.
- Dependencies/integration: `%clang_cl`, `MSYS2_ARG_CONV_EXCL`, `LIB`, `-fuse-ld=link`.
- Risks/study notes: this is a portability-heavy parser test; Windows/MSYS path handling is central.

## `sources/llvm-project/clang/test/Driver/cl-link-at-file.c`
- Purpose: regression test for `/link` inside response files.
- Key coverage: `/link` must stop at the end of the response file and not absorb later `--` or positional inputs.
- Dependencies/integration: `%clang_cl -fuse-ld=link -### @file`.
- Risks/study notes: failure here tends to surface as misleading “argument unused” noise, so the test guards both parsing and user diagnostics.

## `sources/llvm-project/clang/test/Driver/cl-link.c`
- Purpose: tests clang-cl linker argument forwarding and runtime-link behavior.
- Key coverage: `/link` parsing, ASan runtime libraries for EXE and DLL modes, `/MD` vs static-thunk behavior, `/Zi` debug linking, `/libpath` handling, missing object/lib tolerance, `-fuse-ld=lld`, LTO sample profile forwarding, and `-Xlinker`.
- Dependencies/integration: `%clang_cl -###`, `link.exe` vs `lld-link`, sanitizer runtimes.
- Risks/study notes: very order-sensitive and runtime-library-sensitive; linker command construction is the main contract.

## `sources/llvm-project/clang/test/Driver/cl-options.c`
- Purpose: main regression suite for clang-cl option parsing.
- Key coverage: hundreds of mappings, including macro definitions, preprocess modes, FP modes, profile instrumentation/use, GS/Gy/Gw, optimization and debug flags, `CL`/`_CL_` env vars, LTO gating, CFG/EHCONT guard flags, `/clang:` pass-through, `/arm64EC`, `/JMC`, `/funcoverride`, `/d2*` flags, warning remapping, and target/toolchain directory injection.
- Dependencies/integration: `%clang_cl`, `%clang`, env vars, `llvm-profdata`, multiple target triples.
- Risks/study notes: this is the largest command-line compatibility contract in the subset. Many checks are specifically about precedence, ignored-option behavior, or warning suppression.

## `sources/llvm-project/clang/test/Driver/cl-outputs.c`
- Purpose: defines output filename derivation rules for clang-cl.
- Key coverage: `/Fo`, `/o`, `/Fe`, `/Fa`, `/Fi`, default exe/dll/lib names, directory vs filename heuristics, multiple-source restrictions, debug object-file naming, and emit-LLVM/bitcode interactions.
- Dependencies/integration: `%clang_cl -###` across compile, preprocess, asm, analyze, and link flows.
- Risks/study notes: path and extension inference are stateful and precedence-heavy; this file effectively documents the naming algorithm.

## `sources/llvm-project/clang/test/Driver/cl-pch-errorhandling.cpp`
- Purpose: ensures a failing `/Yc` PCH build aborts the follow-on compilation.
- Key coverage: included header error `nope1` must appear, but TU-level `#error nope2` must not.
- Dependencies/integration: `/Yc`, `/FI`, `/Fp`, `-DERR_HEADER`; requires an x86 backend because it exercises the codegen path.
- Risks/study notes: protects the two-stage PCH-with-object pipeline from double-failure behavior.

## `sources/llvm-project/clang/test/Driver/cl-pch-search.cpp`
- Purpose: checks search-path resolution for PCH input headers next to the source file.
- Key coverage: `%S/Inputs/pchfile.cpp` builds successfully with `/Ycpchfile.h /FIpchfile.h`.
- Dependencies/integration: clang-cl PCH creation path; requires x86 target support.
- Risks/study notes: success-only test, so it guards lookup mechanics but not exact command lines.

## `sources/llvm-project/clang/test/Driver/cl-pch-showincludes.cpp`
- Purpose: tests `/showIncludes` output with PCH creation/use and forced includes.
- Key coverage: header print set differs for `/Yc`, `/Yu`, and plain `/FI`; extra `/FI` before/after the PCH header is also filtered differently.
- Dependencies/integration: depends on `Inputs/header*.h` and exact whitespace in include-trace output.
- Risks/study notes: this pins subtle filtering behavior that users often consume in build tools.

## `sources/llvm-project/clang/test/Driver/cl-pch.c`
- Purpose: PCH language-mode coverage for `.c` inputs in clang-cl.
- Key coverage: `/Yc` on C emits `c-header`; `/TP` or `/Tp` make it `c++-header`; later `/TC` restores C.
- Dependencies/integration: `%clang_cl -v` and `FileCheck`.
- Risks/study notes: a focused complement to `cl-pch.cpp`, mainly about language inference.

## `sources/llvm-project/clang/test/Driver/cl-pch.cpp`
- Purpose: comprehensive clang-cl PCH behavior suite.
- Key coverage: `/Yc`, `/Yu`, `/Y-`, `/Fp` naming rules, `/FI` filtering, no-arg `#pragma hdrstop` modes, language overrides, mismatch/multi-input errors, and ignoring PCH flags during preprocess-only modes.
- Dependencies/integration: two-stage driver flow is visible through paired `cc1` commands.
- Risks/study notes: this file is effectively the specification for clang-cl PCH semantics in this subset.

## `sources/llvm-project/clang/test/Driver/cl-permissive.c`
- Purpose: validates `/permissive` and `/permissive-` presets.
- Key coverage: `/permissive` enables `-fno-operator-names` and delayed template parsing; `/permissive-` removes them; `/Zc:twoPhase` can still override the template-parsing part.
- Dependencies/integration: `%clang_cl -###`.
- Risks/study notes: shows that `/permissive` is a bundle of behaviors, not a single flag.

## `sources/llvm-project/clang/test/Driver/cl-response-file.c`
- Purpose: tests Windows-style tokenization of clang-cl response files.
- Key coverage: a trailing backslash before a space in `/I...` remains a literal backslash, and `/DFOO=2` is parsed separately.
- Dependencies/integration: `%clang_cl /c -### @rsp`.
- Risks/study notes: path escaping behavior differs from POSIX clang and is easy to regress.

## `sources/llvm-project/clang/test/Driver/cl-runtime-flags.c`
- Purpose: validates MSVC runtime-library mode selection.
- Key coverage: `/MT`, `/MTd`, `/MD`, `/MDd`, `/LD`, `/Zl`, and `-fms-runtime-lib=*` control `_MT/_DLL/_DEBUG/_VC_NODEFAULTLIB` defines and `--dependent-lib=` entries like `libcmt`, `msvcrt`, `oldnames`.
- Dependencies/integration: both `clang_cl` and plain `%clang --target=...-windows-msvc`.
- Risks/study notes: runtime-library choice is ABI-critical; this file is the visible contract for default-lib injection.

## `sources/llvm-project/clang/test/Driver/cl-showfilenames.c`
- Purpose: covers `/showFilenames` output during actual compilation.
- Key coverage: file basenames are printed before diagnostics, multiple inputs print multiple names, and `/showFilenames-` disables the feature.
- Dependencies/integration: uses `#pragma message "Hello"` and `-fno-integrated-cc1`.
- Risks/study notes: ordering of filename vs warning output matters because build tooling may parse it.

## `sources/llvm-project/clang/test/Driver/cl-sysroot.cpp`
- Purpose: verifies Windows SDK/VC/DIA path synthesis for clang-cl.
- Key coverage: `/winsysroot` or explicit `/diasdkdir`, `/vctoolsdir`, `/winsdkdir` must produce expected include and `-libpath:` entries, including versioned Windows SDK subdirectories.
- Key symbols/config: sample headers define `std::mystring`, `myassert`, and `myotherassert`; the main TU includes `<assert.h>` and `<string>`.
- Risks/study notes: directory layout assumptions are explicit and versioned, so path-normalization changes can break this test quickly.

## `sources/llvm-project/clang/test/Driver/cl-thinlto-backend.c`
- Purpose: ThinLTO backend smoke test in clang-cl mode.
- Key coverage: `-flto=thin` object is accepted by `llvm-lto2`, and `-fthinlto-index=` is forwarded to cc1 with `-x ir`.
- Dependencies/integration: `%clang_cl`, `llvm-lto2`.
- Risks/study notes: backend-handoff coverage only; it does not inspect the resulting linked image.

## `sources/llvm-project/clang/test/Driver/cl-x86-flags.c`
- Purpose: x86 Windows target-feature policy for clang-cl.
- Key coverage: `/arch:` values by bitness, macro effects verified with `-Xclang -verify`, `-tune:`, `/vlen=`, and APX/APXF feature toggles only on supported targets.
- Dependencies/integration: requires x86 registered targets and uses both positive and negative `-###`/compile checks.
- Risks/study notes: the accepted feature spelling set and compatibility rules are large and target-specific; this is a dense policy file.

## `sources/llvm-project/clang/test/Driver/cl-zc.cpp`
- Purpose: tests `/Zc:*` conformance switches and `/kernel` restrictions.
- Key coverage: trigraphs, sized deallocation, aligned new, strict strings, `wchar_t`, thread-safe statics, TLS guards, dllexport inlines, delayed template parsing via `/Zc:twoPhase`, `char8_t`, and `/kernel` conflicts with RTTI/exceptions/`/arch`.
- Dependencies/integration: `%clang_cl -###`.
- Risks/study notes: mixes active flags, ignored flags, and warning-on-disable behavior, so it is partly a compatibility-policy file.

## `sources/llvm-project/clang/test/Driver/cl.c`
- Purpose: establishes the boundary between normal clang mode and clang-cl mode.
- Key coverage: `/?` and `/help` exist only in clang-cl help; CL-only options are absent from normal clang help; clang-cl compile jobs use MSVC diagnostic formatting.
- Dependencies/integration: `%clang` vs `%clang_cl`.
- Risks/study notes: small but foundational driver-mode UX contract.

## `sources/llvm-project/clang/test/Driver/clang-c-as-cxx.c`
- Purpose: regression for `clang++` compiling `.c` inputs as C++.
- Key coverage: emits a deprecation warning and forwards `-x c++` to cc1.
- Dependencies/integration: `%clangxx -###`.
- Risks/study notes: this is visible user-facing behavior, not just internal mode selection.

## `sources/llvm-project/clang/test/Driver/clang-cc1as-target-variant.s`
- Purpose: propagates Darwin target-variant info into `cc1as`.
- Key coverage: base and variant triples, `-target-sdk-version`, and `-darwin-target-variant-sdk-version` for Mac Catalyst/macOS pairings.
- Dependencies/integration: `%clang -###` on assembly input with `-darwin-target-variant`, `-isysroot`, and `-mlinker-version`.
- Risks/study notes: target canonicalization and SDK-version extraction are the important moving parts.

## `sources/llvm-project/clang/test/Driver/clang-exception-flags.cpp`
- Purpose: generic exception-flag precedence test.
- Key coverage: default exceptions for `-target unknown`, interactions among `-fexceptions`, `-fcxx-exceptions`, negations, PlayStation defaults with exceptions off, and `-fassume-nothrow-exception-dtor`.
- Dependencies/integration: `%clang -###`.
- Risks/study notes: this file defines precedence rules rather than backend semantics.

## `sources/llvm-project/clang/test/Driver/clang-g-opts.c`
- Purpose: checks debug-info defaults and DWARF version policy under `-g`.
- Key coverage: no debug by default or with `-g0`, last-option-wins for `-g`/`-g0`, DWARF v5 on Linux, v4 on FreeBSD/Haiku, v2 on old Darwin/OpenBSD, and standalone debug on old Darwin.
- Dependencies/integration: `%clang -### -S`.
- Risks/study notes: platform-default DWARF policy is explicit here and may need adjustment as toolchain defaults evolve.

## `sources/llvm-project/clang/test/Driver/clang-offload-bundler-asserts-on.c`
- Purpose: asserts-enabled debug test for offload bundle code-object compatibility.
- Key coverage: creates several bundled objects and archives, then checks `CodeObjectCompatibility` debug output for exact-match and HIP/OpenMP-compatible target-ID matching.
- Key symbols/config: uses `clang-offload-bundler -debug-only=CodeObjectCompatibility`, `llvm-ar`, and a trivial `A` / `test_func`.
- Risks/study notes: debug-only output is implementation-oriented, but this file makes those matching rules observable and testable.

## `sources/llvm-project/clang/test/Driver/clang-offload-bundler-standardize.c`
- Purpose: verifies standardized target IDs during offload unbundling.
- Key coverage: exact compatibility matches for `hip-amdgcn` `gfx906/gfx908` and `hip-spirv64 ... amdgcnspirv`.
- Dependencies/integration: `clang-offload-bundler`, debug-only compatibility logging, trivial host object generation.
- Risks/study notes: a focused target-ID normalization test; exact spelling is the contract.

## `sources/llvm-project/clang/test/Driver/clang-offload-bundler-zlib.c`
- Purpose: tests compressed offload bundle handling with zlib.
- Key coverage: environment-driven compression, verbose metadata, format versions 2 and 3, `-compression-level`, `-bundle-align`, archive unbundling, and host-elision from `-list`.
- Dependencies/integration: requires zlib and not zstd, plus `diff`, `llvm-ar`, `clang-offload-bundler`.
- Risks/study notes: file-format metadata and verbose text are part of the externally tested behavior here.

## `sources/llvm-project/clang/test/Driver/clang-offload-bundler-zstd.c`
- Purpose: zstd-backed analogue of the zlib offload bundle tests.
- Key coverage: default compressed format v3, verbose size/hash reporting, `-compression-level`, `-bundle-align`, archive unbundling, and no host bundle in `-list`.
- Dependencies/integration: requires zstd, `diff`, `llvm-ar`, `clang-offload-bundler`.
- Risks/study notes: this pins zstd as the selected compression backend when available and fixes its reported metadata format.
