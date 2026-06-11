## `sources/llvm-project/clang/test/Driver/clang-offload-bundler.c`
- Purpose: exhaustive driver/integration test for `clang-offload-bundler` across text, binary, object, and archive modes, including `--help`, `-list`, bundling, unbundling, target parsing, and error reporting.
- Important visible symbols/config: bundle sentinels `__CLANG_OFFLOAD_BUNDLE____START__/END__`, targets like `host-%itanium_abi_triple`, `openmp-*`, `hip-*`, `hipv4-*`, `-allow-missing-bundles`, `-bundle-align`, `-hip-openmp-compatible`; test payload uses `int A` and `test_func`.
- Dependencies/integration: drives `%clang`, `%clangxx`, `obj2yaml`, `llvm-objcopy`, `llvm-ar`, `diff`, and `FileCheck`; validates ELF-section based object bundling via `llvm-objcopy` dry-run and archive behavior via `llvm-ar`.
- Risks/study notes: highly brittle to CLI text, bundle ID formatting, archive member naming, and target-compatibility rules; good reference for host-target cardinality, duplicate-target rejection, HIP target ID compatibility, and mixed HIP/OpenMP archive extraction semantics.

## `sources/llvm-project/clang/test/Driver/clang-s-opts.s`
- Purpose: regression test that `-S`/compile-stage handling does not emit an “argument unused during compilation” warning for `-flto -fno-lto`.
- Important config: one `RUN` line invoking `%clang -### -c -flto -fno-lto`; single `CHECK-NOT`.
- Integration role: tiny driver option-claiming check, ensuring option parsing remains warning-clean.
- Risk/study note: fragile only to diagnostic wording; useful as a minimal option-claim regression.

## `sources/llvm-project/clang/test/Driver/clang-translation.c`
- Purpose: validates translation from user-facing driver flags to `cc1` arguments for many targets and defaults.
- Important config: `FileCheck` prefixes cover `-disable-free`, unwind table modes, Apple default CPUs (`yonah`, `core2`, `core-avx2`, `penryn`), ARM float ABI handling, Android x86 feature defaults, PPC CPU aliases, and many MIPS ABI/CPU mappings.
- Dependencies/integration: pure driver `-###` tests; no runtime output, but broad coverage of target-specific toolchain policy.
- Risks/study notes: dense mapping oracle for default CPU/ABI selection; brittle to any refactor that changes emitted spellings or defaults.

## `sources/llvm-project/clang/test/Driver/clang_cpp.c`
- Purpose: ensures `-include` is not duplicated when `-save-temps` is used.
- Important config: `%clang -S -o - ... -include %t.h -save-temps -###`; `CHECK` then `CHECK-NOT` for a second `-include`.
- Integration role: guards driver temp-pipeline rewriting.
- Risk/study note: very narrow regression test; failure likely means duplicated preprocessor state across temp jobs.

## `sources/llvm-project/clang/test/Driver/clang_f_opts.c`
- Purpose: large driver-option conformance suite for `-f*` behavior, enable/disable precedence, unsupported-warning policy, profiling, vectorization, Objective-C, JMC, Windows defaults, and more.
- Important visible configuration: many `CHECK-*` prefixes encode “last flag wins”, option-to-`cc1` lowering (`-fprofile-*`, `-vectorize-loops`, `-record-command-line`, `-fcf-protection=*`, `-fobjc-direct-precondition-thunk`, `-fjmc`, `-ftrivial-auto-var-init=*`), and warnings/errors for unsupported or invalid values.
- Dependencies/integration: mixes driver `-###`, actual compile invocations, `llvm-profdata`, CUDA host/device split checks, LTO plugin-option checks, and target-specific behavior.
- Risks/study notes: this file is effectively a spec for driver option semantics; it is brittle to diagnostic text and pass-pipeline names, but valuable for studying precedence rules, warning suppression (`-Wno-invalid-command-line-argument`, `-Wno-ignored-optimization-argument`), and cross-target defaults.

## `sources/llvm-project/clang/test/Driver/clang_f_opts.h`
- Purpose: confirms `-fsyntax-only` is propagated on a header input.
- Important config: single `RUN` and `CHECK: -fsyntax-only`.
- Integration role: minimal driver smoke test for syntax-only mode on non-`.c` input.
- Risk/study note: trivial, but catches accidental stage changes for header compilation.

## `sources/llvm-project/clang/test/Driver/clang_f_opts_withspaces.c`
- Purpose: verifies driver behavior when the `clang` executable path contains spaces, specifically for `-frecord-gcc-switches`.
- Important config: copies `%clang` into `"%t.r/with spaces/clang"` and checks escaped path emission with `CHECK-RECORD-GCC-SWITCHES-ESCAPED`.
- Dependencies/integration: requires `static-libs`; depends on shell path quoting and copied binary execution.
- Risks/study notes: path/escaping regression test; comments document inode/signature cache issues on Darwin, so temp-dir cleanup is part of test stability.

## `sources/llvm-project/clang/test/Driver/clang_wrapv_opts.c`
- Purpose: tests interaction among `-fwrapv`, `-fwrapv-pointer`, and `-fstrict-overflow`.
- Important config: `CHECK1/2/3/4` prefixes assert which wrap flags survive after conflicting combinations.
- Integration role: encodes integer/pointer overflow semantics as driver-visible `cc1` flags.
- Risk/study note: useful compact precedence reference; failures imply semantic drift in overflow-model lowering.

## `sources/llvm-project/clang/test/Driver/codegen-data.c`
- Purpose: verifies `-fcodegen-data-generate` and `-fcodegen-data-use[=file]` lower correctly and conflict properly.
- Important config: checks `-mllvm -codegen-data-generate`, `-codegen-data-use-path=default.cgdata`, linker `-plugin-opt=` forms for ELF LTO, `-mllvm` forwarding for Darwin LTO, and special `lld` Mach-O `--codegen-data-generate-path`.
- Integration role: driver-to-LLVM/linker bridge for codegen-data collection/consumption.
- Risks/study notes: platform split is the key detail here: ELF uses plugin opts, Darwin mostly uses `-mllvm`, and LLD Mach-O has its own linker flag.

## `sources/llvm-project/clang/test/Driver/codeview-column-info.c`
- Purpose: checks that CodeView debug mode defaults to `-gno-column-info`, except when explicitly overridden.
- Important config: covers `%clang`, `%clangxx`, `%clang_cl`, `/Z7`, `-gcodeview`, and `-gcolumn-info`; `COLUMN-NOT` ensures explicit column-info suppresses the auto-disable.
- Integration role: Windows debug-info policy test across GCC-style and CL-style drivers.
- Risk/study note: sensitive to default debug flag layering, especially when extra options like sample-profile use are present.

## `sources/llvm-project/clang/test/Driver/color-diagnostics.c`
- Purpose: exercises all color-diagnostics spellings and precedence.
- Important config: tests `-fcolor-diagnostics`, `-fdiagnostics-color[=always|never|auto]`, negated forms, invalid value `foo`, and `-fansi-escape-codes`.
- Integration role: ensures driver emits `-fcolor-diagnostics` to `cc1` only when intended.
- Risks/study notes: “auto” is intentionally off because lit is not in a PTY; that environment dependency is central to understanding expected output.

## `sources/llvm-project/clang/test/Driver/compilation-dir.c`
- Purpose: validates `-fdebug-compilation-dir`/`-ffile-compilation-dir` lowering and default working-directory capture.
- Important config: explicit checks for `"-fdebug-compilation-dir=."` and implicit current directory from `%S`; also covers integrated assembler mode.
- Integration role: debug metadata path policy test for both compiler and assembler frontends.
- Risk/study note: path-sensitive; good reference for aliasing `-ffile-compilation-dir` to debug-compilation-dir behavior.

## `sources/llvm-project/clang/test/Driver/compilation_database.c`
- Purpose: tests `-MJ` compilation database emission, including multiple source-language invocations and syntax-only behavior.
- Important symbols/config: JSON fragments checked for `directory`, `file`, optional `output`, and `arguments`; error path checks opening a nonexistent output file.
- Dependencies/integration: depends on `-MJ -` streaming JSON to stderr/stdout path captured by `FileCheck`.
- Risks/study notes: output ordering and exact JSON field presence matter; syntax-only path is notable because it omits `"output"` and `-o`.

## `sources/llvm-project/clang/test/Driver/compilation_database_multiarch.c`
- Purpose: verifies `-MJ` on Darwin multi-arch driver-only builds and ensures reruns do not accumulate redundant entries.
- Important config: two `-arch` values (`arm64`, `x86_64`), `-mtargetos=macos12`, shared output file, `CHECK-DAG` for two JSON objects plus terminal `EOF`.
- Integration role: tests multi-arch compilation database generation and append semantics.
- Risk/study note: fragile to JSON ordering or duplicate-emission bugs; useful for understanding per-arch entry materialization.

## `sources/llvm-project/clang/test/Driver/compiler-rt-unwind.c`
- Purpose: validates runtime/unwind library selection across ELF, MSVC, and MinGW.
- Important config: combinations of `--rtlib=libgcc|compiler-rt`, `--unwindlib=platform|libunwind|libgcc`, `-shared-libgcc`, `-static-libgcc`; checks `-lgcc_s`, `-lunwind`, `libclang_rt.builtins.a`, `clang_rt.builtins-x86_64.lib`, and diagnostic text for invalid combos.
- Integration role: driver link-line policy test, especially interaction between runtime library family and unwind implementation.
- Risks/study notes: exact library order is important; the file doubles as documentation that `--rtlib=libgcc` requires `--unwindlib=libgcc`.

## `sources/llvm-project/clang/test/Driver/complete-member-pointers.cpp`
- Purpose: checks propagation and cancellation of `-fcomplete-member-pointers`.
- Important config: GCC-style and `clang_cl` invocations; `NOFLAG-NOT` ensures negation removes the flag.
- Integration role: tiny C++ ABI/semantics option-lowering regression.
- Risk/study note: narrow precedence test only.

## `sources/llvm-project/clang/test/Driver/compress-noias.c`
- Purpose: tests debug-section compression flag forwarding when using the external assembler (`-fno-integrated-as`).
- Important config: `-Wa,-compress-debug-sections`, `--compress-debug-sections=zlib`, paired positive/negative forms, and `-gz[=none|zlib|invalid]`.
- Integration role: assembler argument translation test for non-integrated-as toolchains.
- Risks/study notes: distinguishes raw `-Wa` passthrough from driver-generated `-gz` lowering; unsupported-value diagnostic wording is part of the contract.

## `sources/llvm-project/clang/test/Driver/compress-unavailable.s`
- Purpose: verifies warnings when requested compression backend support is unavailable in integrated assembler builds.
- Important config: `-gz`, `-gz=zstd`, `-gz=none`, conditional `%if !zlib` / `%if !zstd`, `NOWARN-NOT` and warning checks.
- Integration role: build-feature-gated diagnostics test.
- Risk/study note: behavior depends on build-time zlib/zstd availability, so the lit conditionals are essential context.

## `sources/llvm-project/clang/test/Driver/compress-zstd.c`
- Purpose: checks successful `-gz=zstd` lowering with zstd-enabled builds.
- Important config: target coverage for Linux and FreeBSD, both `cc1`/`cc1as` and assembler argument checks for `--compress-debug-sections=zstd`.
- Integration role: positive-path complement to the unavailable-compression test.
- Risk/study note: minimal but ABI-tooling relevant because compressed debug section format is toolchain-visible.

## `sources/llvm-project/clang/test/Driver/compress.c`
- Purpose: integrated-assembler variant of debug-section compression tests.
- Important config: same space as `compress-noias.c` but with `-fintegrated-as`; checks `-gz`, explicit `=none|zlib`, multiple targets, and invalid value rejection.
- Integration role: ensures driver and IAS agree on compression option spelling and default lowering.
- Risk/study note: compares both front-end and assembler spellings; target-specific accepted forms matter.

## `sources/llvm-project/clang/test/Driver/config-file-errs.c`
- Purpose: negative tests for `--config` handling.
- Important config: missing argument, nonexistent explicit path, search failures across system/user config dirs, and nested-config boundary error from `config-5.cfg` causing missing `-target` argument.
- Integration role: validates config-file search/reporting UX and parser file-boundary isolation.
- Risks/study notes: diagnostic text and search-order reporting are part of the tested contract; useful reference for how bare-name config lookup is explained.

## `sources/llvm-project/clang/test/Driver/config-file.c`
- Purpose: positive config-file behavior test suite covering search dirs, explicit/full-path configs, nested configs, precedence, multiple configs, and link-only option placement.
- Important config: `--config-system-dir`, `--config-user-dir`, `config-1/2/2a/4/6.cfg`, linker-input config `config-l.cfg`, and checks that `-lm`, `-Bstatic`, `-lhappy` only appear during link steps.
- Integration role: major spec test for config expansion and argument insertion ordering.
- Risks/study notes: especially useful for studying that user-dir precedes system-dir and that linker inputs from config files are deferred to the link phase only.

## `sources/llvm-project/clang/test/Driver/config-file3.c`
- Purpose: exercises relative config includes, binary-directory config discovery, inferred default config names from executable name/driver mode/target, tilde expansion, and Darwin version stripping.
- Important config: symlinked `clang` executables with many names, `CLANG_NO_DEFAULT_CONFIG`, `--no-default-config`, `--driver-mode=`, `-m32/-m64`, and fallback filename sequences like `clang++.cfg`, `<triple>.cfg`.
- Integration role: documents the default-config resolution algorithm encoded in the driver.
- Risks/study notes: very path/name-sensitive; this is the best visible source here for executable-name-derived config precedence and fallback behavior.

## `sources/llvm-project/clang/test/Driver/config-file4.c`
- Purpose: regression test for a bug where many warning/optimization flags plus an empty config should still report the config cleanly.
- Important config: `%S/Inputs/empty.cfg` plus a long warning list and `-O2`; only checks the config file line.
- Integration role: stability test around config parsing amid dense option streams.
- Risk/study note: intentionally narrow; implies prior issue was interaction, not semantics of the listed flags.

## `sources/llvm-project/clang/test/Driver/config-zos.c`
- Purpose: tests z/OS default config discovery from an `etc/clang.cfg` adjacent layout.
- Important config: symlinked `clang`, target `s390x-ibm-zos`, `CLANG_NO_DEFAULT_CONFIG` unset, and `--no-default-config` opt-out.
- Integration role: platform-specific default config search policy test.
- Risk/study note: path layout is the contract under test; confirms opt-out fully suppresses injected defines.

## `sources/llvm-project/clang/test/Driver/config-zos1.c`
- Purpose: validates `CLANG_CONFIG_PATH` behavior on z/OS targets.
- Important config: env var set to a directory, a specific file, and invalid paths; checks discovery of `clang.cfg` vs explicit file and error text for bad values.
- Integration role: environment-controlled config override path.
- Risk/study note: shows directory mode appends `clang.cfg`, while file mode uses the file directly.

## `sources/llvm-project/clang/test/Driver/constructors.c`
- Purpose: verifies when the driver requests `.init_array` support via omission/presence of `-fno-use-init-array`.
- Important config: multiple Linux, Android, FreeBSD, Solaris, ELF targets and explicit `-fuse-init-array` / `-fno-use-init-array`.
- Integration role: target-dependent constructor section policy test.
- Risk/study note: absence of `-fno-use-init-array` is the positive signal; good reminder that defaults are encoded by not emitting a disabling flag.

## `sources/llvm-project/clang/test/Driver/coroutines.c`
- Purpose: ensures plain C compilation does not imply `-fcoroutines`.
- Important config: single `CHECK-NO-CORO-NOT`.
- Integration role: protects language-mode separation.
- Risk/study note: tiny regression test only.

## `sources/llvm-project/clang/test/Driver/coroutines.cpp`
- Purpose: ensures plain C++ compilation likewise does not auto-enable `-fcoroutines`.
- Important config: single negative check.
- Integration role: guards against accidental default enablement in C++ mode.
- Risk/study note: complements the C test; no positive coroutine path here.

## `sources/llvm-project/clang/test/Driver/coverage-ld.c`
- Purpose: tests coverage-related linker additions across Linux, FreeBSD, NetBSD, OpenBSD, and Android.
- Important config: `--coverage` / `-fprofile-arcs`, resource-dir profile runtime library selection, specific linkers (`ld`, `ld.lld`), and absence of `-u__llvm_profile_runtime` in these cases.
- Integration role: link-line policy for profiling runtime libraries.
- Risks/study notes: platform-specific runtime archive path and linker choice are the core assertions; useful ABI-level coverage runtime reference.

## `sources/llvm-project/clang/test/Driver/coverage.c`
- Purpose: validates compile-time coverage file naming and enabling conditions.
- Important config: `-ftest-coverage`, `-fprofile-arcs`, `--coverage`, `-fprofile-dir`, `-dumpdir`, relative/absolute `-o`, and Linux `PWD=/proc/self/cwd` behavior.
- Integration role: ensures `.gcno`/`.gcda` path derivation is stable in single- and multi-source link-style driver invocations.
- Risks/study notes: path synthesis is subtle; this file is the best visible reference for how output basename, `-dumpdir`, and `PWD` affect GCC-compat coverage file locations.

## `sources/llvm-project/clang/test/Driver/cpath.c`
- Purpose: checks environment-variable-driven include path injection.
- Important config: `CPATH`, `C_INCLUDE_PATH`, `CPLUS_INCLUDE_PATH`, `OBJC_INCLUDE_PATH`, `OBJCPLUS_INCLUDE_PATH`; verifies both argv emission and “search starts here” order.
- Integration role: header-search environment compatibility test across language modes.
- Risks/study notes: search ordering and language filtering matter more than mere presence; useful for studying how different env vars map to `-I`, `-c-isystem`, `-cxx-isystem`, `-objc-isystem`, `-objcxx-isystem`.

## `sources/llvm-project/clang/test/Driver/cpp-precomp.c`
- Purpose: confirms legacy Darwin `-cpp-precomp` and `-no-cpp-precomp` are accepted without error.
- Important config: both invocations are `-Werror -fsyntax-only` on `x86_64-apple-darwin11`.
- Integration role: compatibility acceptance test rather than lowering test.
- Risk/study note: no output checks means the contract is “do not reject/warn”.

## `sources/llvm-project/clang/test/Driver/crash-diagnostics-dir-2.c`
- Purpose: checks explicit `-fcrash-diagnostics-dir` lowering.
- Important config: presence/absence of `"-crash-diagnostics-dir=mydumps"` on `-###`.
- Integration role: basic option propagation test.
- Risk/study note: simple complement to the runtime crash reproducer tests.

## `sources/llvm-project/clang/test/Driver/crash-diagnostics-dir-3.c`
- Purpose: verifies crash diagnostics directory can come from `CLANG_CRASH_DIAGNOSTICS_DIR`.
- Important symbols/config: `#pragma clang __debug parser_crash`, env var injection, and checks that emitted repro files live under the configured directory.
- Integration role: runtime crash-report location test.
- Risks/study notes: depends on crash-recovery path handling and temp file naming; useful for env-vs-flag precedence study.

## `sources/llvm-project/clang/test/Driver/crash-diagnostics-dir-4.c`
- Purpose: ensures `-fcrash-diagnostics-dir` is forwarded into LTO plugin options.
- Important config: `-flto` on x86_64 Linux; checks `-plugin-opt=-crash-diagnostics-dir=mydumps`.
- Integration role: link-time crash reproducer configuration test.
- Risk/study note: relevant only when cc1 behavior is delegated into LTO/plugin flows.

## `sources/llvm-project/clang/test/Driver/crash-diagnostics-dir.c`
- Purpose: verifies direct `-fcrash-diagnostics-dir=%t` is honored during an actual compiler crash.
- Important symbols/config: `#pragma clang __debug parser_crash`; diagnostic output must mention generated `.c` reproducer under `%t`.
- Integration role: positive runtime crash-report generation test.
- Risk/study note: practical end-to-end companion to the `-###` propagation tests.

## `sources/llvm-project/clang/test/Driver/crash-ir-repro.cpp`
- Purpose: tests crash reproducer generation when crashing while working with an existing `.ll` output path.
- Important config: first emits `%t.ll`, then recompiles with `-DCRASH` to trigger `#pragma clang __debug parser_crash`; checks both source and `.sh` repro mention.
- Integration role: regression around IR-related crash reproduction paths.
- Risks/study notes: explicitly unsupported under UBSan/HWASan due signal behavior differences, so sanitizer interaction is part of test context.

## `sources/llvm-project/clang/test/Driver/crash-report-clang-cl.cpp`
- Purpose: validates crash repro source/script generation under `clang_cl`.
- Important symbols/config: `#pragma clang __debug crash`, `/Brepro`, `/source-charset:utf-8`, preprocessed `__has_feature(cxx_exceptions)` expansion, and `.sh` script content checks ensuring CL-style args are normalized properly.
- Integration role: CL-driver-specific repro generation and argument sanitization test.
- Risks/study notes: shows that crash scripts intentionally drop some driver-internal options and preserve semantic source rewriting output.

## `sources/llvm-project/clang/test/Driver/crash-report-header.h`
- Purpose: checks crash repro generation when the main input is a header file.
- Important symbols/config: `#pragma clang __debug parser_crash`, verifies saved `.h` source and `.sh` script reference `-main-file-name "crash-report-header.h"`.
- Integration role: unusual-input-type crash-report coverage.
- Risk/study note: ensures repro naming logic is not source-extension-specific.

## `sources/llvm-project/clang/test/Driver/crash-report-multi-arch.c`
- Purpose: verifies Darwin multi-arch crash reproduction captures only the crashing arch, or the first crashing arch.
- Important config: `-arch arm64 -arch arm64e -arch x86_64`, `CLANG_CRASH_DIAGNOSTICS_DIR`, macro-controlled `#pragma clang __debug crash`, and script checks for the selected `-triple`.
- Integration role: multi-arch driver crash isolation policy test.
- Risks/study notes: key study point is that repro scripts strip other `-arch` flags and target only the selected failing architecture.

## `sources/llvm-project/clang/test/Driver/crash-report-no-integrated-cc1.c`
- Purpose: documents that with `-fno-integrated-cc1`, a cc1 crash propagates as a signal instead of integrated crash recovery.
- Important symbols/config: `#pragma clang __debug parser_crash`, `not %crash_opt %clang ... -fno-integrated-cc1`.
- Integration role: negative behavior boundary for out-of-process cc1.
- Risk/study note: intentionally no FileCheck; success is the failing process behavior itself.

## `sources/llvm-project/clang/test/Driver/crash-report-spaces.c`
- Purpose: verifies crash repro generation for source paths containing spaces.
- Important config: source copied to `"crash report spaces.c"`, repro `.c` and `.sh` names must preserve/handle spaces correctly.
- Integration role: path-quoting robustness test in crash reporting.
- Risks/study notes: quoting bugs here would break generated repro scripts; this is path-escaping coverage parallel to the “clang in path with spaces” test.

## `sources/llvm-project/clang/test/Driver/crash-report-with-asserts.c`
- Purpose: tests crash reproduction for assert-style failures (`assert`, `llvm_unreachable`) and checks script sanitization.
- Important symbols/config: `#pragma clang __debug assert` / `llvm_unreachable`, response file `%t.rsp`, env vars like `CC_PRINT_HEADERS`, and many `CHECKSH-NOT` exclusions for include/search-path noise.
- Integration role: crash-script minimization and argument filtering test.
- Risks/study notes: strong signal that repro scripts are deliberately reduced to semantically necessary arguments, not literal original command lines.

## `sources/llvm-project/clang/test/Driver/crash-report.cpp`
- Purpose: end-to-end crash report test for parser crash, generic crash, and fatal error in the GCC-style C++ driver.
- Important symbols/config: `#pragma clang __debug parser_crash|crash|llvm_fatal_error`, response file with many include path flags, `-fcrash-diagnostics[=compiler|all]`, preprocessed `__has_feature(cxx_exceptions)` output, and filtered repro script checks.
- Integration role: primary repro-generation specification for normal C++ driver mode.
- Risks/study notes: like the asserts variant, it documents which flags are preserved vs dropped; also shows default GCC-style `__has_feature(cxx_exceptions)` evaluates true.

## `sources/llvm-project/clang/test/Driver/crel.c`
- Purpose: tests experimental CREL assembler/linker flag handling.
- Important config: `-Wa,--crel`, required companion `--allow-experimental-crel`, negation via `--no-crel`, target restrictions, IAS vs external assembler behavior, and LTO lowering to `-plugin-opt=-crel`.
- Integration role: ABI/tooling-relevant control over experimental relocation encoding.
- Risks/study notes: notable rule is that the allow-experimental gate is enforced for IAS but exempt for `-fno-integrated-as` and LTO forwarding.

## `sources/llvm-project/clang/test/Driver/cross-linux.c`
- Purpose: verifies cross-toolchain assembler/linker discovery and emulation flags for i386, x86_64, and x32.
- Important config: `--gcc-toolchain=%S/Inputs/basic_cross_linux_tree/usr`, `-no-integrated-as`, `-fuse-ld=ld`, target triples, and `-m32`/`-m64` overrides.
- Integration role: cross-compiling tool lookup and emulation-mode selection test.
- Risks/study notes: useful for studying that multilib mode can override the target triple when picking `as`/`ld` args.

## `sources/llvm-project/clang/test/Driver/csky-arch-error.c`
- Purpose: negative tests for invalid CSKY `-march` values.
- Important config: rejects `-march=csky` and uppercase `-march=CK810`.
- Integration role: target option validation coverage.
- Risk/study note: case sensitivity is explicitly part of the contract.

## `sources/llvm-project/clang/test/Driver/csky-arch.c`
- Purpose: maps CSKY `-march` names to `-target-cpu` and feature sets.
- Important config: extensive checks for `ck801` through `ck860v`, asserting feature combinations like `+elrw`, `+trust`, `+nvic`, `+vdspv2`, `+7e10`, `+10e60`.
- Integration role: architecture-profile lowering oracle for the CSKY backend.
- Risks/study notes: dense and brittle, but invaluable for visible ISA/feature composition without reading backend tables.

## `sources/llvm-project/clang/test/Driver/csky-cpus-error.c`
- Purpose: negative tests for unsupported CSKY `-mcpu` values and mismatch scenarios.
- Important config: rejects `-mcpu=generic1` and `-mcpu=generic -march=ck860`.
- Integration role: CPU-name validation coverage.
- Risk/study note: the diagnostics are generic “does not support” messages, so tests pin wording too.

## `sources/llvm-project/clang/test/Driver/csky-cpus.c`
- Purpose: checks accepted CSKY `-mcpu` names and corresponding feature sets.
- Important config: covers `ck801`, `ck801t`, `e801`, `ck802`, `ck802t`; validates `-target-cpu` plus feature flags.
- Integration role: CPU alias lowering test parallel to the `-march` suite.
- Risks/study notes: marked TODO for broader coverage, so visible scope is intentionally partial.

## `sources/llvm-project/clang/test/Driver/csky-mfpu.c`
- Purpose: tests CSKY `-mfpu` and float ABI lowering into target features.
- Important config: values like `fpv2`, `fpv2_divd`, `fpv3`, `fpv3_hf`, `fpv3_hsf`, `fpv3_sdf`, `auto`, plus `-mhard-float`; checks `+hard-float`, `+hard-float-abi`, and specific FPU feature bits.
- Integration role: CSKY floating-point configuration bridge between driver options and backend feature toggles.
- Risks/study notes: good reference that `softfp`/ABI choices affect both feature enablement and runtime expectations; also shows `-mcpu` can constrain which FPU family is expected.

## `sources/llvm-project/clang/test/Driver/csky-toolchain.c`
- Purpose: checks CSKY toolchain defaults and multilib selection in a Linux SDK.
- Important config: base `-cc1` triple `csky`, default `-fno-signed-char`, and two link-line scenarios selecting default libc sysroot vs `ck860v` multilib paths from `%S/Inputs/multilib_csky_linux_sdk`.
- Integration role: end-to-end CSKY driver/toolchain path resolution test.
- Risks/study notes: path layout and runtime object/library ordering are core; good study source for how `-march` affects multilib sysroot choice.

## `sources/llvm-project/clang/test/Driver/cspgo-lto.c`
- Purpose: tests context-sensitive PGO path forwarding under ThinLTO, including Darwin `lld` and Darwin `ld`.
- Important config: `-fprofile-use`, `-fcs-profile-generate[=directory]`, `-flto=thin`, and emitted `--cs-profile-path` / `-mllvm -cs-profile-path` / `--cs-profile-generate`.
- Integration role: bridges front-end profile options into link-time sample-profile controls.
- Risks/study notes: platform split is the point: ELF-like plugin opts, Darwin `lld` native flags, Darwin `ld` via `-mllvm`.

## `sources/llvm-project/clang/test/Driver/cuda-cross-compiling.c`
- Purpose: tests the standalone NVPTX CUDA target path without a host CUDA compilation flow.
- Important config: `-ccc-print-phases`, `-ccc-print-bindings`, `ptxas`, `clang-nvlink-wrapper`, `-march=sm_61`, missing-arch diagnostics, LTO exception, `--cuda-feature=+ptx63`, startup/libc inclusion, and CUDA path forwarding.
- Integration role: driver-phase, tool-binding, and link-arg specification for direct NVPTX compilation.
- Risks/study notes: this file is a compact spec for NVPTX-only mode; crucial details are explicit GPU arch requirements, `.o`/`.cubin` handling, and runtime library injection for profiling/sanitizers.

## `sources/llvm-project/clang/test/Driver/cxa-atexit.cpp`
- Purpose: validates default and override behavior for `-fno-use-cxa-atexit` and `-fregister-global-dtors-with-atexit` across targets.
- Important config: broad target matrix (Windows flavors, Cygwin, Hexagon, XCore, MTI, MIPS, Solaris, AIX, Darwin/Linux/AIX destructor registration toggles).
- Integration role: target-runtime ABI policy test for global destructor registration.
- Risks/study notes: absence vs presence is meaningful; study point is that different targets default differently for `use-cxa-atexit` and separate `register-global-dtors-with-atexit`.

## `sources/llvm-project/clang/test/Driver/cxx-abi-flag.cpp`
- Purpose: confirms `-fc++-abi=` is passed through to `cc1`.
- Important config: values `itanium`, `fuchsia`, `microsoft` paired with matching targets.
- Integration role: C++ ABI selection passthrough regression.
- Risk/study note: minimal but ABI-relevant.

## `sources/llvm-project/clang/test/Driver/cxx-operator-names.cpp`
- Purpose: checks precedence of `-foperator-names` vs `-fno-operator-names`.
- Important config: two orderings with positive/negative FileCheck assertions.
- Integration role: small C++ lexical/keyword option precedence test.
- Risk/study note: pure “last flag wins” coverage.

## `sources/llvm-project/clang/test/Driver/cxx-static-destructors.cpp`
- Purpose: verifies lowering of `-fc++-static-destructors` modes.
- Important config: modes `all`, `none`, `thread-local`, shorthand positive flag, and `-fno-c++-static-destructors`.
- Integration role: C++ codegen-policy option passthrough.
- Risk/study note: concise reference for accepted spellings and cancellation behavior.

## `sources/llvm-project/clang/test/Driver/cxx20-fdirectives-only.cpp`
- Purpose: tests `-fdirectives-only` in normal preprocessing and automatic header-unit preprocessing.
- Important config: `-std=c++20 -E`, manual `-fdirectives-only`, and implicit addition under `-fmodule-header=user`.
- Integration role: C++20 header-unit preprocessing pipeline test.
- Risks/study notes: key behavior is that header-unit preprocessor jobs implicitly adopt directives-only mode.

## `sources/llvm-project/clang/test/Driver/cxx20-header-units-01.cpp`
- Purpose: checks direct `-x c++-*header*` forms for header unit emission.
- Important config: `-xc++-user-header`, `-xc++-system-header`, `-xc++-header-unit-header`, and default `.pcm` naming from input basename.
- Integration role: front-end driver surface for header-unit generation.
- Risk/study note: useful baseline for filename-to-PCM naming rules.

## `sources/llvm-project/clang/test/Driver/cxx20-header-units-02.cpp`
- Purpose: tests user-facing `-fmodule-header[=user|system]` options for C++20 header units.
- Important config: user/system mode on `.hh`, `.h`, `vector`, and absolute-path input; checks emitted `-emit-header-unit`, inferred `-x`, and `.pcm` output name.
- Integration role: higher-level CLI mapping onto the header-unit machinery.
- Risk/study note: complements the `-x` test by showing the public option surface.

## `sources/llvm-project/clang/test/Driver/cygwin.cpp`
- Purpose: validates Cygwin toolchain header search, TLS/exception defaults, linker mode flags, and cross-toolchain assembler discovery.
- Important config: i686 and x86_64 cygwin targets, sysroot/resource-dir, `--stdlib=platform`, `-static`, `-shared`, cross `--gcc-toolchain`, and checks for `-femulated-tls`, `-exception-model=dwarf|seh`, and internal include paths.
- Integration role: platform toolchain policy and path-resolution test for Cygwin/MSYS-like layouts.
- Risks/study notes: path assertions are detailed and toolchain-layout-sensitive; very useful for understanding target-to-host normalization (`*-windows-cygnus`).

## `sources/llvm-project/clang/test/Driver/darwin-arm64-target.c`
- Purpose: checks that `-target aarch64-apple-darwin` plus `-miphoneos-version-min=8.0` normalizes to an iOS `arm64` triple.
- Important config: expects `"-triple" "arm64-apple-ios8.0.0"`.
- Integration role: Darwin target/platform canonicalization test.
- Risk/study note: small but important for Apple platform remapping logic.

## `sources/llvm-project/clang/test/Driver/darwin-as.c`
- Purpose: tests Darwin external assembler invocation details.
- Important config: `-no-integrated-as`, combinations of `-static`/`-dynamic`, target versions, and `-arch armv6`; checks `as` options like `-Q`, `-force_cpusubtype_ALL`, `-static`.
- Integration role: Darwin assembler tool invocation policy.
- Risk/study note: subtle version-dependent behavior (`darwin10` vs `darwin11`) is part of the contract.

## `sources/llvm-project/clang/test/Driver/darwin-asan-destructor.c`
- Purpose: verifies AddressSanitizer destructor mode defaults on Darwin kernel/kext-style builds.
- Important config: `-fsanitize=address` with `-mkernel` and/or `-fapple-kext`, defaulting to `-fsanitize-address-destructor=none`, with explicit override to `global`.
- Integration role: sanitizer runtime policy test for non-userland Apple environments.
- Risk/study note: compact but semantically important, since destructor behavior affects runtime registration.

## `sources/llvm-project/clang/test/Driver/darwin-asan-nofortify.c`
- Purpose: checks that ASan disables `_FORTIFY_SOURCE` on Darwin during preprocessing.
- Important config: `-E -dM -fsanitize=address -target x86_64-darwin`; expected macro `#define _FORTIFY_SOURCE 0`.
- Integration role: preprocessor-visible sanitizer environment adjustment.
- Risk/study note: simple macro contract with libc/header implications.

## `sources/llvm-project/clang/test/Driver/darwin-builtin-modules.c`
- Purpose: tests when Darwin adds `-fbuiltin-headers-in-system-modules`.
- Important config: “old” SDK/target combinations expect the flag; newer SDKs/platforms (including DriverKit and a fake modern SDK) must not emit it.
- Integration role: Darwin SDK-version-sensitive module/header policy test.
- Risks/study notes: this is version-gated behavior; SDK contents and target OS version jointly control emission.

## `sources/llvm-project/clang/test/Driver/darwin-debug-flags.c`
- Purpose: verifies Darwin debug flag embedding, especially `RC_DEBUG_OPTIONS`.
- Important symbols/config: LLVM IR `DICompileUnit` `flags:` contents, path escaping for `-I "path with \spaces"`, and assembler-vs-compiler distinction between `-dwarf-debug-flags` and `-dwarf-debug-producer`.
- Integration role: debug metadata provenance test.
- Risks/study notes: string escaping is central here; useful example of how command-line flags are recorded into DWARF-related metadata.

## `sources/llvm-project/clang/test/Driver/darwin-debug-prefix-map.c`
- Purpose: checks `RC_DEBUG_PREFIX_MAP` environment variable is translated to `-fdebug-prefix-map`.
- Important config: valid `old=new` and invalid `illegal` forms.
- Integration role: Darwin build-environment debug-path remapping test.
- Risk/study note: env var parsing itself is under test, not just flag forwarding.

## `sources/llvm-project/clang/test/Driver/darwin-debug-prefix-map.s`
- Purpose: same as the `.c` variant, but on assembler input.
- Important config: identical `RC_DEBUG_PREFIX_MAP` checks.
- Integration role: ensures debug-prefix remapping is consistent across language frontends.
- Risk/study note: confirms behavior is not C/C++-specific.

## `sources/llvm-project/clang/test/Driver/darwin-dsymutil.c`
- Purpose: tests Darwin `dsymutil` phase insertion, bindings, and output naming, including multi-arch `lipo` flows.
- Important config: `-ccc-print-phases`, `-ccc-print-bindings`, multiple `-arch`, `-g`, `-dsym-dir`, and link-arg-preserving multiarch output names.
- Integration role: debug-symbol post-link pipeline specification for Darwin.
- Risks/study notes: very valuable for studying phase graph structure: compile -> per-arch link -> lipo -> dsymutil, with dsymutil omitted when only linking an existing object.

## `sources/llvm-project/clang/test/Driver/darwin-embedded-search-paths-libcxx.c`
- Purpose: checks default header search paths for the MachO embedded driver variant when default libc++ is enabled.
- Important config: `arm64-apple-none-macho`, SDK-rooted `usr/local/include` and `usr/include`, optional libc++ `include/c++/v1`, absence of framework paths, and explicit embedded override paths via `-nostdlibinc`.
- Integration role: header-search policy test for embedded MachO, distinct from normal Darwin driver behavior.
- Risks/study notes: key takeaway is “no framework search paths” and special handling of alternate embedded include roots.

## `sources/llvm-project/clang/test/Driver/darwin-embedded-search-paths.c`
- Purpose: same embedded MachO header-search test, but for builds where libc++ is not the default C++ stdlib.
- Important config: verifies no libc++ path for plain C++ unless `-stdlib=libc++` is requested; otherwise mirrors the embedded include path behavior.
- Integration role: documents how CLANG default stdlib configuration affects the embedded MachO driver.
- Risk/study note: this and the libcxx-specific variant together encode build-configuration-dependent expectations.

## `sources/llvm-project/clang/test/Driver/darwin-embedded.c`
- Purpose: tests Apple embedded/MachO ARM architecture handling, especially float ABI defaults and matching runtime library selection.
- Important config: various `-arch` (`armv6m`, `armv7m`, `armv7em`, `armv8m.*`, `armv8.1m.main`), `-fPIC`, `-mfloat-abi=*`, and expected runtime libraries `libclang_rt.soft_*` / `hard_*`.
- Integration role: links target CPU/ABI policy to compiler-rt multilib selection for embedded Apple targets.
- Risks/study notes: ABI and runtime library coupling is the central study point; “softfp links soft runtime” is explicitly encoded.

## `sources/llvm-project/clang/test/Driver/darwin-fapple-link-rtlib.c`
- Purpose: checks `-fapple-link-rtlib` causes compiler-rt linkage on Darwin/firmware targets.
- Important config: iOS target with `-nostdlib`, `-static`, default link; firmware target path; checks presence/absence of `-lSystem` and specific runtime archives.
- Integration role: Apple runtime-linking policy test outside the normal standard-library path.
- Risk/study note: notable split between userland iOS and firmware-style embedded runtime linkage.

## `sources/llvm-project/clang/test/Driver/darwin-framework-search-paths.c`
- Purpose: validates default framework search path injection on Darwin and suppression under `-nostdinc` / `-nostdlibinc`.
- Important config: SDK-rooted `System/Library/Frameworks`, `System/Library/SubFrameworks`, `Library/Frameworks`.
- Integration role: Darwin header/framework search policy test.
- Risk/study note: framework search behavior is distinct from the embedded MachO tests, which explicitly expect none.

## `sources/llvm-project/clang/test/Driver/darwin-header-search-libcxx-2.cpp`
- Purpose: tests Darwin libc++ header search precedence among executable-adjacent install paths, symlink-relative paths, and sysroot paths.
- Important config: copied static `clang`, symlinked launch paths, `-stdlib=libc++`, custom sysroots with/without `usr/include/c++/v1`, and checks for precedence `(1) symlink-adjacent > (2) toolchain-adjacent > (3) sysroot`.
- Integration role: driver header discovery policy for libc++ on Darwin.
- Risks/study notes: highly path-layout-sensitive; this is the clearest visible source for libc++ include precedence when the compiler binary is relocated or symlinked.
