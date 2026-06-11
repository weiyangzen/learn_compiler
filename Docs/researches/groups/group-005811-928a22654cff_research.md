## `sources/llvm-project/clang/test/Driver/ident_md.c`
Purpose: regression test that emitted LLVM IR contains `!llvm.ident` metadata. Important config is the `-emit-llvm -S` pipeline and loose `FileCheck` patterns over metadata nodes; integration-wise it protects Clang’s version stamping into IR. Risk/study note: it only checks presence/shape, not exact contents, so formatting or string-detail regressions may evade it.

## `sources/llvm-project/clang/test/Driver/ignore-xcoff-visibility.cpp`
Purpose: verifies `-mignore-xcoff-visibility` is accepted for AIX/XCOFF and rejected on non-AIX PowerPC Linux. The important symbols are `CHECK`/`ERROR` prefixes against `-###` driver output; dependency is target-specific option validation in the driver. Risk: string-matched diagnostics are brittle if wording changes.

## `sources/llvm-project/clang/test/Driver/ignored-pch.cpp`
Purpose: exercises `-ignore-pch` precedence for both PCH creation and consumption. Important configuration is the staged temp-directory setup plus `CHECK-EMIT-PCH`, `CHECK-INCLUDE-PCH`, and `CHECK-IGNORE-PCH-NOT`; integration role is to ensure driver cc1 argument emission drops PCH-related flags when requested. Study note: this is mainly an option-suppression/precedence test, not a semantic PCH validation.

## `sources/llvm-project/clang/test/Driver/immediate-options.c`
Purpose: tests immediate driver actions like `--help`, `--help-hidden`, and `-dumpversion`. Important checks ensure Clang-only visible options appear, hidden-only options stay hidden, and Flang-only options are absent; integration role is CLI surface curation. Risk: help text churn can break the test without behavior changes.

## `sources/llvm-project/clang/test/Driver/implicit-function-as-error.c`
Purpose: verifies 64-bit iOS/watchOS configurations promote implicit function declarations to errors. The body intentionally calls undeclared `printf` and `radar_10894044_not_declared`, using `-Xclang -verify` expected diagnostics; integration role is platform-default diagnostic policy. Study note: the source is minimal because the signal is entirely in target/arch/min-version selection.

## `sources/llvm-project/clang/test/Driver/incompatible_sysroot.c`
Purpose: checks `-Wincompatible-sysroot` warnings across Apple platform/SDK combinations, including visionOS simulator cases and opt-out with `-Wno-incompatible-sysroot`. Dependencies are target parsing plus SDK-name extraction from test sysroots; integration role is guarding driver-side platform/sysroot compatibility heuristics. Risk: these checks are broad but string-based, so SDK naming changes can invalidate many cases.

## `sources/llvm-project/clang/test/Driver/incremental-linker-compatible.c`
Purpose: verifies forwarding and last-option-wins semantics for `-m[no-]incremental-linker-compatible`. Important coverage includes Linux, MinGW/Win32 defaults, and UEFI behavior via `-###`; integration role is cc1 option plumbing with target gating. Study note: most assertions are about absence as much as presence.

## `sources/llvm-project/clang/test/Driver/indirect-tls-seg-refs.c`
Purpose: tests precedence for `-mtls-direct-seg-refs` vs `-mno-tls-direct-seg-refs` on x86_64 Linux. The only symbols are `TLSDIRECT` and `NO-TLSDIRECT` checks against driver output; integration role is correct option folding before cc1. Risk: narrow coverage, but it cleanly pins the precedence rule.

## `sources/llvm-project/clang/test/Driver/inhibit-downstream-commands.c`
Purpose: ensures frontend parse failure with `-no-integrated-as` suppresses downstream assembler and linker failures. The invalid source text forces an early error, and `CHECK-NOT` confirms no extra tool-failure noise; integration role is driver error short-circuiting. Study note: `XFAIL` marks known unsupported environments.

## `sources/llvm-project/clang/test/Driver/inline-asm.c`
Purpose: covers driver handling of `-fasm-blocks` and `-f[no-]gnu-inline-asm`, especially last-option-wins behavior. Important checks are direct cc1 flag presence/absence in `-###` output; integration role is frontend option translation for inline-assembly modes. Risk: only command emission is checked, not parsing/runtime behavior of assembly syntax.

## `sources/llvm-project/clang/test/Driver/instrprof-ld.c`
Purpose: large matrix test for `-fprofile-instr-generate` linker/runtime library selection across Linux, BSDs, Darwin family, Windows, and MinGW. Important configuration includes `-resource-dir`, synthetic sysroots, `-fuse-ld`, shared vs nonshared, and dependent-lib emission; integration role is driver selection of the correct `libclang_rt.profile*` artifact and linker flavor. Study note: this is a key ABI/runtime-path regression net, but it is very sensitive to runtime naming/layout changes.

## `sources/llvm-project/clang/test/Driver/integrated-as.c`
Purpose: tests integrated assembler activation for C compilation and `-save-temps`, including explicit `-fintegrated-as` and opt-out with `-fno-integrated-as`. Important checks are `cc1as` presence and absence of `-mrelax-all`; integration role is driver phase selection between cc1/cc1as/external assembler. Risk: scope is mostly x86/RISC-V command shaping, not generated object semantics.

## `sources/llvm-project/clang/test/Driver/integrated-as.s`
Purpose: exercises assembler-source handling under the integrated assembler, including `-Wa`, `-Xassembler`, DWARF version forwarding, include paths, PIC mode, and debug compilation dir. Dependencies are `cc1as` argument parsing and driver splitting of comma-joined `-Wa` payloads; integration role is precise assembler-flag translation. Study note: this file is a compact map of assembler argument canonicalization rules.

## `sources/llvm-project/clang/test/Driver/invalid-offload-options.cpp`
Purpose: negative test for invalid `--offload=` target parsing in HIP mode. Important config is `-x hip`, a fake HIP path, and `not %clang -###`; integration role is early validation of offload target names before deeper compilation setup. Risk: only the generic error string is checked.

## `sources/llvm-project/clang/test/Driver/invalid-version.cpp`
Purpose: validates target-triple version parsing, especially rejecting Android-style suffixes like `androidS` and accepting valid Android/WASI triples. Important checks are normalized triples in `-###` output and exact invalid-version diagnostics; integration role is target parsing/sanitization at driver entry. Study note: it also documents accepted WASI spelling variants.

## `sources/llvm-project/clang/test/Driver/ios-simulator-arcruntime.c`
Purpose: checks that Objective-C ARC runtime selection follows simulator/device OS version settings for iOS/tvOS/watchOS. Important symbols are the checked normalized triples and `-fobjc-runtime=` values; integration role is Darwin platform/version mapping into ObjC runtime defaults. Risk: test ties runtime spelling directly to deployment-version lowering.

## `sources/llvm-project/clang/test/Driver/ir-exception-model.c`
Purpose: verifies exception model forwarding when compiling IR/LLVM input for wasm, including `-fwasm-exceptions` and raw `-Xclang -exception-model=*`. The important checks are plain cc1 arguments, even for invalid values like `arst`; integration role is driver passthrough rather than semantic validation. Study note: this intentionally asserts propagation, not acceptance.

## `sources/llvm-project/clang/test/Driver/krait-cpu.c`
Purpose: ensures `-mcpu=krait` normalizes the triple to ARMv7 and accepts mixed-case CPU names. Important configuration is the repeated mixed-case invocations and `CHECK-CPUV7A` on `-triple`; integration role is CPU-name canonicalization in target selection. Risk: minimal coverage beyond default arch inference.

## `sources/llvm-project/clang/test/Driver/lanai-mcmodel.c`
Purpose: validates accepted `-mcmodel` values for Lanai and rejection of unsupported ones. Important checks are direct `-mcmodel=*` forwarding and the target-specific error string; integration role is argument validation for a niche backend. Study note: this is a pure driver policy test.

## `sources/llvm-project/clang/test/Driver/lanai-toolchain.c`
Purpose: smoke test that `-target lanai-unknown-unknown -v` reports the expected target. It depends on stderr capture plus `grep`; integration role is basic toolchain identity. Risk: very shallow, but useful as a bring-up guard for the Lanai toolchain path.

## `sources/llvm-project/clang/test/Driver/lanai-unknown-unknown.cpp`
Purpose: ABI/data-layout test for Lanai using emitted LLVM IR. Important symbols are global `align_*` initializers, return-type calling-convention checks (`signext`/`zeroext`), builtin typedefs, and `sizeof`-driven template instantiations; integration role is locking down Lanai frontend ABI assumptions visible in IR. Study note: this is one of the few files here that tests actual target layout semantics rather than just driver arguments.

## `sources/llvm-project/clang/test/Driver/large-data-threshold.c`
Purpose: tests `-mlarge-data-threshold` applicability and defaults under x86_64 medium/large code models, plus rejection elsewhere. Important checks cover explicit value forwarding, medium/large defaults, small-model diagnostic, and unsupported-arch error; integration role is target/code-model-conditioned flag handling. Risk: defaults are hard-coded expectations.

## `sources/llvm-project/clang/test/Driver/ld-path.c`
Purpose: verifies `--ld-path=` resolution order across `-B`, `COMPILER_PATH`, `PATH`, relative/absolute names, and interaction with `-fuse-ld=` and `-working-directory`. Important dependencies are environment mutation and sysrooted fake linker trees; integration role is driver linker executable discovery. Study note: this test documents the distinction between bare names and slash-containing paths.

## `sources/llvm-project/clang/test/Driver/linker-opts.c`
Purpose: checks library search path propagation from `LIBRARY_PATH`, platform-specific linker-driver behavior, and unused-argument diagnostics. Important configuration includes Darwin and Itanium-ABI link lines plus a negative check that some include-related flags do not trigger warnings during object linking; integration role is clean separation of compile-only vs link-relevant options. Risk: environment-sensitive behavior is partly constrained by `REQUIRES: native`.

## `sources/llvm-project/clang/test/Driver/linker-wrapper-canonical-prefixes.c`
Purpose: ensures `clang-linker-wrapper` resolves sibling `clang` via the symlinked executable path and forwards `--no-canonical-prefixes` to sub-invocations. Dependencies include synthetic executables, offload object packaging, and dry-run output; integration role is wrapper self-location and tool re-entry behavior. Risk: path-resolution behavior is platform-sensitive and string-checked.

## `sources/llvm-project/clang/test/Driver/linker-wrapper-hip-amdgcnspirv.c`
Purpose: regression test for HIP AMD SPIR-V target spelling passed to `clang-offload-bundler`. Important symbol is the expected `-targets=...,hip-spirv64-amd-amdhsa--amdgcnspirv` string; integration role is correct offload triple canonicalization in the linker wrapper. Study note: this is narrowly targeted at a previously broken runtime-recognition path.

## `sources/llvm-project/clang/test/Driver/linker-wrapper-hip-no-rdc.c`
Purpose: tests HIP non-RDC `clang-linker-wrapper` flow when emitting `.hipfb` directly, including per-arch temporary image naming and final bundling. Dependencies are AMDGPU target registration, `lld`, `llvm-offload-binary`, `clang-offload-bundler`, and platform-specific filename normalization (`:` vs `@`); integration role is device-link packaging without relocatable device code. Risk: high external-tool dependence makes failures noisy but valuable.

## `sources/llvm-project/clang/test/Driver/linker-wrapper-image.c`
Purpose: validates the LLVM IR module synthesized by `clang-linker-wrapper` for embedded OpenMP, CUDA, HIP, and SYCL images across ELF/COFF/Mach-O/relocatable modes. Important symbols include synthetic globals like `@.omp_offloading.device_image`, fatbin wrappers, ctor registration functions, and runtime calls such as `__tgt_register_lib`, `__cudaRegisterFatBinary`, and `__hipRegisterFunction`; integration role is the ABI contract between wrapper-generated host stubs and offload runtimes. Study note: this is dense but foundational for understanding how embedded offload images become host-visible registration code.

## `sources/llvm-project/clang/test/Driver/linker-wrapper-llvm-help.c`
Purpose: confirms `clang-linker-wrapper` accepts LLVM-option listing forms via `-mllvm --help` and `--offload-opt=--help`. Important checks look for pass-manager options only available through LLVM option forwarding; integration role is CLI exposure of lower-level optimizer help. Risk: help text can shift, but the selected options are relatively stable.

## `sources/llvm-project/clang/test/Driver/linker-wrapper.c`
Purpose: comprehensive dry-run matrix for `clang-linker-wrapper` device-link orchestration across OpenMP/CUDA/HIP/SYCL, archives, overrides, parallel jobs, relocatable links, compression, target IDs, linker-arg forwarding, and error handling. Important symbols are the expected subcommands (`clang`, `fatbinary`, `clang-offload-bundler`, `llvm-objcopy`), image naming conventions, and wrapper options like `--device-linker`, `--offload-opt`, `--clang-backend`, and `--override=image=*`; integration role is the central executable-level contract for heterogeneous linking. Study note: this file is the best high-level map of wrapper behavior, but many assertions are order/path sensitive.

## `sources/llvm-project/clang/test/Driver/linux-as.c`
Purpose: large matrix for how Linux targets pass endian, CPU, arch, FPU, float-ABI, PIC, and target-default assembler flags to external `as`. Important coverage spans ARM/Thumb/AArch64, PPC, SPARC, S390X, and PowerPC64 variants via `-no-integrated-as`; integration role is driver translation from frontend target options to GNU assembler CLI. Risk: target-default assumptions are encoded literally, so backend default changes will ripple here.

## `sources/llvm-project/clang/test/Driver/linux-cross.cpp`
Purpose: validates Linux cross-toolchain discovery for headers, libraries, multilib, dynamic linker, and platform runtime defaults across Arch, Debian, Gentoo, musl, OpenEmbedded, Cray, and per-target runtime-directory setups. Important symbols are `-internal-isystem`, `-internal-externc-isystem`, and `-L` expectations against synthetic sysroots; integration role is GCC/libc++/libstdc++ discovery under cross compilation. Study note: this file pairs closely with `linux-header-search.cpp` and `linux-ld.c`, but focuses on full cross-toolchain path resolution.

## `sources/llvm-project/clang/test/Driver/linux-default-pie.c`
Purpose: checks the build-time feature `default-pie-on-linux` makes plain Linux links default to PIE. Important checks are cc1 PIC flags and final linker `-pie`; integration role is configuration-driven default policy rather than user-specified behavior. Risk: gated by `REQUIRES`, so it only runs in builds with that default enabled.

## `sources/llvm-project/clang/test/Driver/linux-header-search.cpp`
Purpose: exercises header-search path construction on Linux for libc++, libstdc++, sysroots with and without trailing slash, Gentoo layouts, Debian multiarch, musl-like cases, OpenEmbedded, Cray, and loongarch/mips-specific trees. Important symbols are the exact `-internal-isystem` and `-internal-externc-isystem` chains passed to cc1; integration role is frontend include-path discovery independent of linking. Study note: this is the primary reference for Linux header-search heuristics and distro-specific path conventions.

## `sources/llvm-project/clang/test/Driver/linux-ld-args.c`
Purpose: isolates user linker-argument forwarding rules, including mixed `-Xlinker`/`-Wl` forms, argument ordering, `-rdynamic`, `-z` pairs, and Linux rejection of OpenBSD-only `-nopie`. Important checks are on final `ld` token ordering rather than sysroot discovery; integration role is the `gnutools::Linker::ConstructJob` pass-through layer. Risk: exact ordering is intentionally tested, so benign reordering can fail it.

## `sources/llvm-project/clang/test/Driver/linux-ld.c`
Purpose: the main Linux linker-construction regression suite, covering crt object selection, `-L` search paths, multilib switching, `-m` emulation mode, dynamic-linker paths, hash-style policy, GCC vs compiler-rt runtimes, Android specifics, musl linkers, distro/sysroot discovery, and fast-math/profile-related startup objects. Important dependencies are many synthetic sysroots plus platform flags like `-static-pie`, `-mabi`, `-fandroid-pad-segment`, and `-ffast-math`; integration role is end-to-end validation of driver-produced linker command lines. Study note: this file is the canonical map of Linux target/linker policy in Clang, but it is also the most brittle due to sheer coverage and path specificity.

## `sources/llvm-project/clang/test/Driver/linux-multilib.yaml`
Purpose: declarative test fixture for custom multilib selection. Important schema elements are `MultilibVersion`, an exclusive `Groups` entry (`build-type`), `Variants` for `.`, `debug`, `release`, and `noexcept`, and a typed `Flags` value set; integration role is feeding driver multilib selection, `-print-multi-directory`, and `-print-multi-lib`. Risk/study note: with `Mappings: []`, behavior is intentionally simple and good for learning the config model.

## `sources/llvm-project/clang/test/Driver/linux-musl-header-search.cpp`
Purpose: verifies header-search ordering differences on Linux musl, especially that resource headers come after `/usr/include`, and checks `-nobuiltininc`/`-nostdlibinc` suppression. Important symbols are the expected include-path orderings in cc1 arguments; integration role is musl-specific header-search policy. Risk: ordering-only tests are sensitive but useful because musl differs from glibc expectations.

## `sources/llvm-project/clang/test/Driver/linux-per-target-runtime-dir.c`
Purpose: tests per-target runtime directory lookup for libc++ and compiler-rt artifacts, especially versioned Android target directories. Important checks are `-L` paths relative to per-target resource dirs and `-print-file-name`/`-print-libgcc-file-name` outputs for `libc++.so` and `libclang_rt.builtins.a`; integration role is runtime artifact discovery when resources are split by target. Study note: Android API bucketing behavior is explicitly encoded here.

## `sources/llvm-project/clang/test/Driver/lit.local.cfg`
Purpose: local Lit configuration for Driver tests. Important configuration sets accepted suffixes, injects a `%clang_cc1` substitution that intentionally errors in driver tests, adds `%crash_opt`, strips environment variables that would perturb driver behavior, and exposes `lld`/`ppc_linux_default_ieeelongdouble` features; integration role is test-harness normalization. Risk: environment scrubbing is essential, so accidental edits here can destabilize the whole directory.

## `sources/llvm-project/clang/test/Driver/lld-repro.c`
Purpose: checks that linker crash diagnostics/reproducer tarballs are emitted for `lld` link failures when configured, including stdin source input that cannot be re-preprocessed. Important symbols are response-file setup, `-gen-reproducer=error`, `-fcrash-diagnostics=*`, and checks for both the undefined-symbol error and reproducer notes; integration role is crash-diagnostics plumbing between Clang and the linker. Study note: it also verifies negative cases where linker reproducers should not be produced.

## `sources/llvm-project/clang/test/Driver/loongarch-abi-error.c`
Purpose: negative ABI-validation test for invalid 32-bit/64-bit LoongArch ABI combinations. Important checks are exact `unknown target ABI` diagnostics for impossible `-mabi` values; integration role is frontloaded target-ABI validation. Risk: narrow but useful for preventing silent fallback.

## `sources/llvm-project/clang/test/Driver/loongarch-abi.c`
Purpose: verifies default and explicit LoongArch ABI selection from both target triple suffixes and `-mabi`, with command-line override precedence. Important symbol is `"-target-abi"` in `-###` output for `ilp32*` and `lp64*`; integration role is driver ABI derivation/canonicalization. Study note: this is the reference test for triple-implied ABI vs explicit ABI override.

## `sources/llvm-project/clang/test/Driver/loongarch-as.s`
Purpose: tests that external assembler invocations for LoongArch receive the correct `-mabi`. Important config is `-fno-integrated-as` plus `FileCheck -DABI=*`; integration role is driver-to-GNU-assembler ABI flag forwarding. Risk: only ABI forwarding is covered, not other LoongArch assembler flags.

## `sources/llvm-project/clang/test/Driver/loongarch-features.c`
Purpose: checks emitted LLVM IR target feature strings for default LoongArch32 and LoongArch64 targets. Important symbol is the function attribute `"target-features"` showing `+32bit` vs `+64bit,+d,+f,+lsx,+relax,+ual`; integration role is backend feature-default exposure through IR. Study note: this is a concise baseline for default LoongArch feature sets.

## `sources/llvm-project/clang/test/Driver/loongarch-ias.s`
Purpose: integrated-assembler counterpart to `loongarch-as.s`, ensuring cc1as receives the right `-target-abi`. Important checks cover both loongarch32 and loongarch64 defaults and explicit `-mabi`; integration role is driver-to-cc1as ABI propagation. Risk: again, scope is intentionally narrow and argument-oriented.

## `sources/llvm-project/clang/test/Driver/loongarch-mannotate-tablejump.c`
Purpose: verifies `-m[no-]annotate-tablejump` toggles the internal cc1 switch `-loongarch-annotate-tablejump`, with last-option-wins behavior. Integration role is flag lowering from user-facing option to backend/frontend internal knob. Study note: the test only observes cc1 emission, not generated code annotations.

## `sources/llvm-project/clang/test/Driver/loongarch-march-error.c`
Purpose: negative test for unsupported LoongArch CPU names supplied through `-march`. Important checks assert the exact unknown-CPU diagnostic and that valid CPU names are listed in the follow-up note; integration role is target-CPU validation and user guidance. Risk: valid-CPU list wording can change as support expands.

## `sources/llvm-project/clang/test/Driver/loongarch-march.c`
Purpose: broad LoongArch CPU/ISA feature mapping test that checks both `-###` cc1 arguments and emitted LLVM IR for several architecture names (`la32v1.0`, `la32rv1.0`, `loongarch64`, `la464`, `la64v1.0`, `la64v1.1`, `la664`). Important symbols are `-target-cpu`, ordered `-target-feature` flags, `-target-abi`, and IR attribute strings; integration role is the main contract between `-march` spelling and enabled backend features. Study note: this is the most informative LoongArch feature-derivation test in the set.

## `sources/llvm-project/clang/test/Driver/loongarch-mdiv32.c`
Purpose: tests the `-mdiv32`/`-mno-div32` toggle in both cc1 command lines and emitted IR features, including precedence. Important symbols are `"-target-feature" "+div32"` / `"-div32"` and matching IR attribute fragments; integration role is user option to backend feature bit translation. Risk: it assumes feature-string visibility is stable.
