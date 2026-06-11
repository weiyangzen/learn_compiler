## `sources/llvm-project/clang/test/Driver/aarch64-toolchain.c`
Purpose: large bare-metal AArch64 driver regression matrix for linker choice, sysroot inference, runtime/unwind library selection, C vs C++ stdlib wiring, and `-static-pie`. Key configuration is the lit/FileCheck prefix family (`LLD-AARCH64-BAREMETAL`, `CXX-AARCH64-BAREMETAL-LIBCXX`, `AARCH64-BAREMETAL-UNWINDLIB`, etc.) plus `%S/Inputs/basic_aarch64_gcc_tree` and `%S/Inputs/lld`. Integration role: validates how the driver synthesizes `-cc1` include paths, startup objects, linker path, search paths, and grouped libs for `aarch64-none-elf`; risks are high brittleness to argument ordering, runtime naming, GCC tree layout, and sysroot fallback logic. Study note: this is the most complete visible specimen of Clang’s bare-metal driver contract for AArch64.

## `sources/llvm-project/clang/test/Driver/aarch64-tsv110.c`
Purpose: checks that `-mcpu=tsv110` selects target CPU `tsv110`, while `-mtune=tsv110` leaves `-target-cpu` as `generic`. Important symbols are the `TSV110` and `TSV110-TUNE` prefixes across both `aarch64` and `arm64` spellings and little-endian variants. Integration role: guards CPU/tune parsing aliases in the driver; risk is mainly exact triple spelling and the current driver policy that tuning does not change the emitted `-target-cpu`.

## `sources/llvm-project/clang/test/Driver/aarch64-v81a.c`
Purpose: validates `-march=armv8.1a` and `armv8.1-a` parsing for AArch64, including endianness normalization. Key checks assert `-target-cpu generic`, feature `+v8.1a`, and default `+neon` for both `aarch64` and `aarch64_be`, plus `arm64` alias coverage. Integration role: locks down architecture-string parsing and triple rewriting; risk is feature default drift, especially if baseline NEON assumptions or triple text change.

## `sources/llvm-project/clang/test/Driver/aarch64-v82a.c`
Purpose: same pattern as v8.1, but for `armv8.2a`/`armv8.2-a`. Important checks are `+v8.2a`, `+neon`, and correct little/big-endian triples. Integration role: regression coverage for march parsing and endian-sensitive triple selection; study note: compare against v8.1/v8.3 files to see the shared template with only feature token changes.

## `sources/llvm-project/clang/test/Driver/aarch64-v83a.c`
Purpose: ensures `armv8.3a`/`armv8.3-a` map to generic CPU plus feature `+v8.3a`, with `+neon` and proper BE/LE triples. Dependencies are just `%clang` plus FileCheck regexes matching `aarch64{{(--)?}}` and `aarch64_be`. Risk is command-line feature ordering and triple spelling changes.

## `sources/llvm-project/clang/test/Driver/aarch64-v84a.c`
Purpose: driver test for `-march=armv8.4a` normalization, again across endian modes. Key configuration is the `GENERICV84A` / `GENERICV84A-BE` prefixes asserting `+v8.4a` and `+neon`. Integration role: protects incremental Arm ISA-version support in the driver; study note: this family is useful for diffing when a new architecture level is added.

## `sources/llvm-project/clang/test/Driver/aarch64-v85a.c`
Purpose: same march parsing coverage for `armv8.5a`/`armv8.5-a`. Important checks are generic CPU, `+v8.5a`, `+neon`, and BE/LE triple mapping. Risk is low individually, but these files are a broad regression net against accidental alias/parser regressions.

## `sources/llvm-project/clang/test/Driver/aarch64-v86a.c`
Purpose: validates `armv8.6a` handling. Important symbols are `GENERICV86A` and `GENERICV86A-BE`, which check generic CPU and features `+v8.6a` and `+neon`. Integration role: visible template-based test coverage for newly recognized `-march` levels.

## `sources/llvm-project/clang/test/Driver/aarch64-v87a.c`
Purpose: same matrix for `armv8.7a`/`armv8.7-a`. Dependencies are `%clang` and FileCheck only; integration role is to ensure the driver’s feature mapping produces `+v8.7a` with correct endian-specific triples. Risk is mostly duplication maintenance across the ISA-version ladder.

## `sources/llvm-project/clang/test/Driver/aarch64-v88a.c`
Purpose: `armv8.8a`/`armv8.8-a` parsing test. Important checks stay consistent: generic CPU, `+v8.8a`, `+neon`, and BE/LE triple correctness. Study note: these files test driver-level feature exposure, not backend semantic correctness.

## `sources/llvm-project/clang/test/Driver/aarch64-v89a.c`
Purpose: regression test for `armv8.9a` parsing. Important prefixes `GENERICV89A` and `GENERICV89A-BE` assert generic CPU plus `+v8.9a` and `+neon`; integration role is identical to the other v8.x march tests. Risk: one file comment/run block is tightly packed, so edits can easily disturb manifest-order readability.

## `sources/llvm-project/clang/test/Driver/aarch64-v8a.c`
Purpose: base Armv8-A architecture mapping test, including `arm64` alias handling and endian normalization. Key checks are `+v8a`, `+neon`, generic CPU, and correct triple transitions among `aarch64`, `aarch64_be`, and `arm64`. Study note: this is the baseline reference for the later v8.x files.

## `sources/llvm-project/clang/test/Driver/aarch64-v91a.c`
Purpose: tests Armv9.1-A defaults, notably that `+sve` and `+sve2` accompany `+v9.1a`. Important prefixes cover both `aarch64` and `aarch64_be` across endian overrides. Integration role: documents the driver’s architectural default-feature bundle for early v9 levels; risk is future Arm baseline changes.

## `sources/llvm-project/clang/test/Driver/aarch64-v92a.c`
Purpose: same as v9.1, but for `armv9.2a`, with checks for `+v9.2a`, `+sve`, and `+sve2`. Dependencies are pure lit/FileCheck. Study note: compare this with v9.3/v9.4, where the visible default-feature set becomes smaller.

## `sources/llvm-project/clang/test/Driver/aarch64-v93a.c`
Purpose: validates `armv9.3a` parsing for both endian modes. Important checks only require `+v9.3a` on generic CPU; unlike v9.1/v9.2, no explicit `+sve/+sve2` checks are present here. Risk/study note: that visible difference likely matters when auditing default-feature policy changes.

## `sources/llvm-project/clang/test/Driver/aarch64-v94a.c`
Purpose: same pattern for `armv9.4a`, checking only `+v9.4a` on generic CPU and correct BE/LE triples. Integration role: regression coverage for new march string support. Risk is mostly maintenance duplication.

## `sources/llvm-project/clang/test/Driver/aarch64-v95a.c`
Purpose: expands beyond base march parsing to validate new Armv9.5-A default features (`+cpa`, `+faminmax`, `+lut`) and explicit opt-in subfeatures (`+pauth-lr`, `+tlbiw`). Important configuration is split into base `GENERICV95A`/`GENERICV95A-BE` and feature-specific prefixes. Integration role: checks both default feature bundles and feature-suffix parsing; risk is sensitivity to feature ordering and defaults.

## `sources/llvm-project/clang/test/Driver/aarch64-v96a.c`
Purpose: Armv9.6-A driver test covering default `+cmpbr` and many opt-in feature suffixes (`+f8f16mm`, `+f8f32mm`, `+lsfe`, `+sme2p2`, `+ssve-aes`, `+sve2p2`, `+sve-aes2`, `+sve-bfscale`, `+sve-f16f32mm`, `+lsui`, `+occmo`, `+pops`). Integration role: this is a visible catalog of newly surfaced AArch64 feature names accepted by the driver. Risk: very broad string-level surface area makes this file easy to break with renames or feature regrouping.

## `sources/llvm-project/clang/test/Driver/aarch64-v97a.c`
Purpose: Armv9.7-A coverage for base defaults `+fprcvt` and `+sve2p3`, plus additional suffix-enabled features like `+sme2p3`, `+sve-b16mm`, `+f16mm`, `+lscp`, `+tlbid`, `+mtetc`, and `+gcie`. Dependencies are `%clang` and FileCheck on generic CPU. Study note: together with `aarch64-vfat.c`, this shows the newest visible feature namespace in this subset.

## `sources/llvm-project/clang/test/Driver/aarch64-v9a.c`
Purpose: base Armv9-A test that asserts `+v9a`, `+sve`, and `+sve2` defaults for both normal and BE triples. Important prefixes are `GENERICV9A` and `GENERICV9A-BE`. Integration role: baseline for the v9.x series.

## `sources/llvm-project/clang/test/Driver/aarch64-vfat.c`
Purpose: tests “Future Architecture Technologies” feature suffixes layered on `armv9.7a`: `+mops-go`, `+poe2`, `+tev`, and `+btie`. Integration role: pure driver acceptance/forwarding test for emerging feature names. Risk: likely to churn with spec naming changes.

## `sources/llvm-project/clang/test/Driver/addrsig.c`
Purpose: checks default and overridden `-faddrsig` behavior across Linux, Windows, Darwin, PS4, Android, and integrated/non-integrated assembler paths. Important configuration is the `ADDRSIG` vs `NO-ADDRSIG` prefixes plus `XFAIL: gentoo`. Integration role: protects target- and assembler-dependent defaults; risk is distro-specific defaults and platform policy changes.

## `sources/llvm-project/clang/test/Driver/aix-as.c`
Purpose: verifies AIX assembler invocation policy: system `as` for `-fno-integrated-as`, correct `-a32/-a64` and `-many`, support for `-Xassembler` and `-Wa`, multi-input handling, and `+modern-aix-as` target feature only with integrated assembler. Integration role: important driver coverage for AIX’s split integrated/system assembler behavior. Risks are order-sensitive command matching and platform-specific warnings; study note: the `CHECK-IAS`/`CHECK-NOIAS` and `CHECK-MODERN-AS-*` prefixes expose both driver job construction and cc1 feature toggles.

## `sources/llvm-project/clang/test/Driver/aix-constructor-alias.c`
Purpose: confirms AIX compilation adds `-mconstructor-aliases` for both 32- and 64-bit powerpc targets. Integration role: small regression guard for AIX-specific codegen ABI policy. Risk is minimal but this could fail if the flag becomes implicit and stops being printed.

## `sources/llvm-project/clang/test/Driver/aix-data-sections.c`
Purpose: verifies `-fdata-sections` is on by default for AIX. Important check is a single `CHECK` against the cc1 line. Integration role: protects an AIX default that likely matters for TLS/layout/linker semantics; risk is straightforward default-policy drift.

## `sources/llvm-project/clang/test/Driver/aix-default-target-triple.c`
Purpose: runtime-style driver test ensuring default AIX target triple resolution does not degrade to `unknown`. Important configuration is `REQUIRES: system-aix` and the `-v` output check `Target: {{.*}}-aix{{.*}}`. Integration role: guards host-detection logic rather than per-flag forwarding; risk is environment dependence because it uses the host default target.

## `sources/llvm-project/clang/test/Driver/aix-err-options.c`
Purpose: checks that `-G` is rejected uniformly for 32- and 64-bit AIX XCOFF targets in preprocessing, LLVM emission, compile, assembly, and link-like invocations. Integration role: negative test for unsupported-option diagnostics. Study note: this is a compact example of using `not %clang` plus multiple phases to ensure consistent front-door rejection.

## `sources/llvm-project/clang/test/Driver/aix-gsplit-dwarf.c`
Purpose: verifies `-gsplit-dwarf` is rejected on AIX with a target-specific error for both 32- and 64-bit targets. Integration role: keeps unsupported debug-format policy explicit. Risk is low; only diagnostic text changes will move it.

## `sources/llvm-project/clang/test/Driver/aix-integrated-as.c`
Purpose: asserts that integrated assembler is the AIX default, meaning cc1 emits objects directly and external `as` flags like `-a32/-a64` are absent. Integration role: complements `aix-as.c` by focusing on default mode. Risk is tied to whether driver output continues to expose `-emit-obj` in the same way.

## `sources/llvm-project/clang/test/Driver/aix-ld.c`
Purpose: exhaustive AIX linker-driver matrix covering 32/64-bit defaults, pthreads, profiling (`-p`, `-pg`), static/shared, library search paths, `-nostdlib`/`-nodefaultlibs`/`-nostartfiles`/`-nostdlib++`, C++ runtime ordering, export-list handling, PGO/LTO debug-section flags, OpenMP runtime selection, per-target runtime dirs, relocatable `-r`, and passthrough linker option `-K`. Important symbols are the many `CHECK-LD*` prefixes plus resource-dir/sysroot input trees; integration role is central AIX link job coverage. Risks are very high brittleness to argument order and exact library/startfile policy; one visible hazard is the apparently unterminated `CHECK-LD64-PROF` line for `usr/lib/profiled`, which is worth inspecting in the real file.

## `sources/llvm-project/clang/test/Driver/aix-link-options-on-non-aix.c`
Purpose: ensures AIX-only link options `-b`, `-K`, and `-mxcoff-build-id=` are rejected on non-AIX targets, even in both compile and link contexts. Integration role: negative coverage preventing AIX option leakage into Linux toolchains. Risk is only diagnostic-string churn.

## `sources/llvm-project/clang/test/Driver/aix-maix.c`
Purpose: checks GCC-compat AIX bitmode options `-maix64` and `-maix32` rewrite the target appropriately on AIX, and are rejected on non-AIX. Important checks are `Target: powerpc-ibm-aix` vs `powerpc64-ibm-aix` and the broad `ERROR` match. Study note: the error check is intentionally loose (`unsupported option '-maix`) and not a full string match.

## `sources/llvm-project/clang/test/Driver/aix-mcpu-default.c`
Purpose: verifies the default AIX target CPU is `pwr7` across AIX 7.1, 7.2, and unspecified levels, with user override via `-mcpu=pwr6`. Integration role: documents driver default CPU policy rather than backend CPU selection. Risk: any platform-default retuning will break many checks at once.

## `sources/llvm-project/clang/test/Driver/aix-object-mode.c`
Purpose: tests `OBJECT_MODE` environment handling on AIX for default target triple selection, including precedence of explicit `-m32/-m64` and diagnostics for invalid values. Integration role: this guards host-environment integration, not just argv parsing. Risk is environment dependence due to `REQUIRES: system-aix`.

## `sources/llvm-project/clang/test/Driver/aix-pragma-pack.c`
Purpose: verifies AIX XCOFF targets pass `-fxl-pragma-pack`. Integration role: tiny regression guard for IBM/XL-compatible structure packing behavior. Risk is low.

## `sources/llvm-project/clang/test/Driver/aix-print-runtime-dir.c`
Purpose: checks `-print-runtime-dir` output for AIX with per-target runtime subdirectories and unknown environment components. Important symbols are the four `PRINT-RUNTIME-DIR*` prefixes. Integration role: protects driver filesystem layout reporting for runtime libraries.

## `sources/llvm-project/clang/test/Driver/aix-print-search-dirs.c`
Purpose: ensures `-print-search-dirs` on AIX includes sysrooted `/usr/lib` and `/lib` in library search output for both 32- and 64-bit targets. Integration role: user-visible reporting test rather than job construction. Risk is formatting drift in `-print-search-dirs`.

## `sources/llvm-project/clang/test/Driver/aix-quadword-atomics-abi.c`
Purpose: tests acceptance of `-mabi=quadword-atomics` only on 64-bit AIX and rejection on 32-bit AIX. Important checks use emitted cc1 args and unsupported-option diagnostics. Integration role: ABI-option gating for target width. Risk is low, but it depends on exact option spelling in diagnostics.

## `sources/llvm-project/clang/test/Driver/aix-rpath.c`
Purpose: validates AIX `-rpath` synthesis into `-blibpath`, “last one wins” behavior with explicit `-blibpath`, and hard errors when `-rpath` is combined with `-bnolibpath` or explicit `-blibpath` in direct, `-Wl,`, or `-Xlinker` forms. Integration role: important argument-conflict logic coverage for AIX linker emulation. Study note: the checks are string-level and sensitive to exact merged path formatting.

## `sources/llvm-project/clang/test/Driver/aix-rtlib.c`
Purpose: confirms `-print-libgcc-file-name` on AIX resolves to compiler-rt builtins archives, including per-target runtime dir layouts. Important checks distinguish `lib/aix/libclang_rt.builtins-powerpc{,64}.a` from `lib/<triple>/libclang_rt.builtins.a`. Integration role: guards runtime lookup policy and naming conventions.

## `sources/llvm-project/clang/test/Driver/aix-save-reg-params.c`
Purpose: checks that `-msave-reg-params` is forwarded only when requested on AIX XCOFF targets. Integration role: small driver passthrough test for a PPC/AIX ABI-affecting option. Risk is only cc1 printout changes.

## `sources/llvm-project/clang/test/Driver/aix-shared-lib-tls-model-opt.c`
Purpose: validates the AIX-only `-maix-shared-lib-tls-model-opt` option by checking the emitted LLVM IR function attributes include `+aix-shared-lib-tls-model-opt` only on supported 64-bit AIX, and are rejected elsewhere. Integration role: bridges driver option gating to IR-level target feature emission. Study note: this is a good pattern for testing driver flags via emitted IR attributes rather than `-###`.

## `sources/llvm-project/clang/test/Driver/aix-small-local-exec-dynamic-tls.c`
Purpose: checks AIX-only 64-bit TLS model tuning options `-maix-small-local-exec-tls` and `-maix-small-local-dynamic-tls`, their IR attributes, and the requirement for `-fdata-sections`. Integration role: option gating plus feature-attribute forwarding. Risks: the diagnostic regexes are broad and the checks depend on LLVM IR attribute naming staying stable.

## `sources/llvm-project/clang/test/Driver/aix-toolchain-include.cpp`
Purpose: verifies AIX system include path construction for C and C++, including OpenXL C++ headers, builtin includes, OpenMP headers, and `usr/include`, plus suppression under `-nostdinc`, `-nostdlibinc`, `-nobuiltininc`, and `-nostdinc++`. It also checks that `-stdlib=libstdc++` is unimplemented on AIX. Integration role: primary include-search regression test for the AIX toolchain; risk is path-layout brittleness and vendor SDK path assumptions.

## `sources/llvm-project/clang/test/Driver/aix-vec_extabi.c`
Purpose: tests PowerPC AIX vector ABI selection, ensuring `-mabi=vec-extabi` is forwarded and default/`vec-default` modes do not emit it. Integration role: ABI-switch passthrough coverage. Visible risk: the prompt shows a stray `/` line before `EXTABI`, which is worth checking in the actual source because it could be an accidental typo.

## `sources/llvm-project/clang/test/Driver/altivec-asm.S`
Purpose: ensures assembling an empty file with `-maltivec` does not implicitly include `altivec.h`. Integration role: catches accidental frontend header injection into assembler flows. Risk is minimal and the test is intentionally tiny.

## `sources/llvm-project/clang/test/Driver/amdgpu-features.c`
Purpose: covers AMDGPU target-ID and feature-option lowering to `-target-feature`, including `xnack`, `sramecc`, `tgsplit`, `wavefrontsize64`, `cumode`, and precise-memory toggles. Integration role: core driver regression net for AMDGPU per-architecture feature parsing. Risks are exact feature-name spelling and interaction order for enabling/disabling options.

## `sources/llvm-project/clang/test/Driver/amdgpu-hip-system-arch.c`
Purpose: tests HIP `--offload-arch=native` discovery via an external `amdgpu-arch`-like tool, including failure, empty output, successful `gfx906`, and malformed `CLANG_TOOLCHAIN_PROGRAM_TIMEOUT`. Important dependencies are temporary shell scripts under `%t`. Integration role: guards external tool invocation, timeout parsing, and diagnostic quality for HIP system-arch detection.

## `sources/llvm-project/clang/test/Driver/amdgpu-invalid-target-id.s`
Purpose: negative tests for malformed AMDGPU target IDs in `-mcpu=...`, covering missing separators, duplicated features, unknown features, unsupported feature/arch combos, and malformed colons/signs. Integration role: validates target-ID parser diagnostics at the driver front end. Risk is low beyond exact error text.

## `sources/llvm-project/clang/test/Driver/amdgpu-multilib.yaml`
Purpose: combined lit test and multilib config schema sample for AMDGPU. The YAML defines `MultilibVersion`, an exclusive `build-type` group, variants `debug`, `release`, and `noexcept`, and a custom flag namespace; the surrounding RUN lines verify directory selection, layering, `-print-multi-directory`, `-print-multi-lib`, exclusivity, and invalid-flag diagnostics. Integration role: tests the generic multilib-selection engine with a GPU target. Risk: both parser schema and selection policy are encoded here, so format or semantics changes can break many checks at once.

## `sources/llvm-project/clang/test/Driver/amdgpu-openmp-sanitize-options.c`
Purpose: extensive OpenMP-offload sanitizer matrix for AMDGPU, checking host/device ASan enablement, xnack requirements, unsupported sanitizers, ROCm path failure modes, sanitizer-coverage rejection/warnings, and `-Xarch_device` hard errors. Important symbols are the large prefix set (`HOSTSAN`, `GPUSAN`, `SAN`, `NOXNACK`, `INVALIDCOMBINATION*`, `WARNSANCOV`, etc.) and `%S/Inputs/rocm`. Integration role: critical coverage for how the driver splits sanitizer intent between host and AMDGPU device pipelines. Risks are very high brittleness to tool invocation formatting, offload-binary metadata text, and sanitizer policy changes.

## `sources/llvm-project/clang/test/Driver/amdgpu-openmp-system-arch-fail.c`
Purpose: negative OpenMP offload-arch autodetection tests using fake `amdgpu_arch` tools that fail or return empty output. Integration role: narrower companion to the HIP system-arch test, but for `-fopenmp-targets=amdgcn-amd-amdhsa`. Risk is environment/tool-script dependence.

## `sources/llvm-project/clang/test/Driver/amdgpu-openmp-toolchain.c`
Purpose: validates the OpenMP offload compilation/link pipeline for AMDGPU, including phase graphs, bindings, temp-file flows, target ID packaging, device library inclusion, optimizer option forwarding, atomic-alignment warnings, and libc++ include suppression for device compilation. Integration role: this is the central visible driver test for AMDGPU OpenMP job orchestration. Risks are high because nearly every tool name and phase edge is asserted textually.

## `sources/llvm-project/clang/test/Driver/amdgpu-toolchain.c`
Purpose: covers non-OpenMP AMDGPU toolchain behavior: assembler/link flows, DWARF version 5 default, unresolved-symbol passthrough, LTO plugin opts from target ID, `-fuse-ld=ld` normalization to `ld.lld`, relocatable vs shared linking, startup files, ROCm bitcode linking, and per-target runtime archives for profile/ubsan. Integration role: broad regression coverage for AMDGPU standalone driver behavior. Study note: the `-plugin-opt=mcpu` and `-mattr` checks are especially useful when tracking target-ID lowering into the linker plugin interface.

## `sources/llvm-project/clang/test/Driver/analyze.c`
Purpose: checks that static analyzer invocation preserves ordinary compile flags, here specifically `-msse` becoming `-target-feature +sse` alongside `-analyze`. Integration role: simple sanity test that analyzer jobs inherit frontend target features. Risk is low.

## `sources/llvm-project/clang/test/Driver/analyzer-target-enabled-checkers.cpp`
Purpose: verifies the default static-analyzer checker set varies by target triple, with Darwin adding `osx`, Linux omitting it, and Windows using a narrower unix checker subset. Integration role: regression guard for driver-side analyzer checker presets. Risk is checker-bundle churn and exact ordering in the cc1 command.

## `sources/llvm-project/clang/test/Driver/android-installed-libcxx.cpp`
Purpose: tests libc++ header discovery relative to the Clang installation directory on Android, requiring an Android-specific include subdirectory before it is used, and preferring versioned target directories when available. Integration role: protects installed-toolchain header search rules independent of GCC toolchain detection. Risk is path construction brittleness around target-versioned include directories.

## `sources/llvm-project/clang/test/Driver/android-link.cpp`
Purpose: checks Android linker defaults: 4 KiB vs 16 KiB max page size, AArch64 Cortex-A53 erratum fix flag defaults/overrides, and architecture-dependent application of those flags. Integration role: driver coverage for Android-target linker policy. Study note: the visible split between ARM and AArch64/x86_64 page-size defaults is the main behavior under test.

## `sources/llvm-project/clang/test/Driver/android-ndk-standalone.cpp`
Purpose: validates header and library search paths for an Android NDK-style standalone toolchain with libc++ or libstdc++, including multilib selection for ARM/Thumb/ARMv7/AArch64/x86. Important dependencies are `%S/Inputs/basic_android_ndk_tree` and numerous `CHECK-*` path assertions. Integration role: major regression suite for Android GCC-toolchain-derived search logic. Risks are path-layout and multilib-order brittleness.

## `sources/llvm-project/clang/test/Driver/android-pie.c`
Purpose: checks that Android targets default to `-pie`, allow user override with `-no-pie`, and suppress PIE under `-static`, `-shared`, or `-r`. Integration role: protects Android linker default policy across several triples. Risk is mostly policy drift with Android platform defaults.

## `sources/llvm-project/clang/test/Driver/android-standalone.cpp`
Purpose: older standalone-toolchain path test using `%S/Inputs/basic_android_tree`, validating libstdc++ include roots and sysroot/library search paths for ARM and AArch64/arm64. Integration role: complements the NDK-tree test with a simpler historical layout. Risk is that this encodes legacy toolchain structure assumptions.

## `sources/llvm-project/clang/test/Driver/android-unversioned-fallback-warning.cpp`
Purpose: checks warnings when versioned Android target directories are unavailable and the driver falls back to unversioned include/lib/runtime directories for API 21, while API 23+ uses versioned paths without warning. Integration role: user-facing diagnostic coverage for Android install-dir fallback logic. Risk is warning-text and path-format fragility.

## `sources/llvm-project/clang/test/Driver/apple-arm64-arch.c`
Purpose: ensures `-arch arm64` on Darwin resolves to an `arm64-apple-macosx...` triple. Integration role: small host-Darwin arch-mapping check. Risk is deployment-target version formatting changes.

## `sources/llvm-project/clang/test/Driver/apple-clang-defaults.c`
Purpose: vendor-specific test asserting Apple Clang does not default to in-process cc1, while explicit `-fintegrated-cc1` does. Integration role: protects Apple-vendor driver default behavior. Dependency is `REQUIRES: clang-vendor=com.apple.clang`.

## `sources/llvm-project/clang/test/Driver/apple-kext-mkernel.c`
Purpose: checks `-mkernel` behavior for x86 and ARM on Darwin: disabling red zone, forcing `-fno-rtti`, handling `-fno-builtin`, suppressing `-fcommon`, and enabling ARM target features like `+long-calls` and `+strict-align`. Integration role: ABI/policy coverage for kernel-style builds. Risk is that target-feature checks are order-sensitive and ARM section comments are a bit dense.

## `sources/llvm-project/clang/test/Driver/apple-os-triples.c`
Purpose: tests Apple triple rewriting across tvOS, iOS, watchOS, simulators, and DriverKit, combining target triples with deployment flags and `-arch`. Integration role: regression net for the driver’s Apple-platform triple synthesis rules. Study note: this is purely about the `-cc1 -triple` text, not SDK or linker behavior.

## `sources/llvm-project/clang/test/Driver/apple-silicon-arch.c`
Purpose: same functional goal as `apple-arm64-arch.c`, but gated on `apple-silicon-mac`. Integration role: host-specific assurance that `-arch arm64` resolves to an Apple Silicon macOS triple in that environment. Risk is environment dependence.

## `sources/llvm-project/clang/test/Driver/arc.c`
Purpose: validates ObjC ARC diagnostics: legacy runtime rejection on old Apple targets, OS X pre-10.6 rejection, and no ARC diagnostic for non-ObjC source kinds. Integration role: language-mode-sensitive driver/frontend diagnostic coverage. Study note: the `# foo` line is intentionally invalid preprocessing text to prove the correct error path wins or does not win depending on source language.

## `sources/llvm-project/clang/test/Driver/arch-arm64e.c`
Purpose: extensive pointer-authentication flag coverage: manual enablement on `arm64`, default arm64e policy on iOS/macOS/Mach-O, per-flag disablement, and default CPU selection (`apple-a12` vs `apple-m1`). Integration role: key driver test for surfacing ptrauth policy as explicit cc1 flags. Risks are high because the full flag bundle is asserted verbatim and in order.

## `sources/llvm-project/clang/test/Driver/arch-armv7k.c`
Purpose: checks `armv7k` maps to `cortex-a7` and uses the expected exception model behavior, including the watchOS/thumb edge case where SJLJ remains relevant for a different arch. Integration role: targeted Apple watch architecture mapping test. Risk is small but the mixed-arch/watchOS scenario is subtle.

## `sources/llvm-project/clang/test/Driver/arch-specific-libdir-rpath.c`
Purpose: verifies that resource-dir arch-specific runtime library subdirectories are added to `-L`, and conditionally to `-rpath`, for sanitizer/OpenMP cases on Linux and Android, plus a per-target runtime-dir layout variant. Integration role: important driver coverage for runtime search path injection policy. Risks are path-layout sensitivity and policy coupling to `-shared-libasan`, `-frtlib-add-rpath`, and `-fopenmp`.

## `sources/llvm-project/clang/test/Driver/arch-specific-libdir.c`
Purpose: tests that the driver adds `{resource-dir}/lib/linux/<arch>` to link search paths only when that subdirectory exists, across i386/i686/x86_64/arm/aarch64. Integration role: lower-level companion to the rpath test, focusing only on `-L` behavior. Risk is path regex brittleness.

## `sources/llvm-project/clang/test/Driver/arch.c`
Purpose: simple LLVM IR triple check showing `armv7a-unknown-linux-gnueabi` canonicalizes to `armv7-...`, while `armv8a` remains `armv8a-...`. Integration role: tiny canonicalization regression test. Study note: this is backend-emitted IR triple behavior, not `-###` text.

## `sources/llvm-project/clang/test/Driver/arclite-link-external-toolchain.c`
Purpose: negative test for `-fobjc-link-runtime` when an external Xcode SDK lacks `libarclite_macosx.a`, ensuring the error suggests increasing the deployment target and still shows user libs like `-lfoo`. Integration role: driver diagnostics around ARC runtime discovery in SDK-backed link flows. Risk is file-path-dependent message text.

## `sources/llvm-project/clang/test/Driver/arclite-link.c`
Purpose: broader ARC runtime link-policy test: when arclite is required or not, suppression under `-nostdlib`, unused-argument behavior under compile-only ARC, and arm64e/macOS exceptions where arclite should not appear. Integration role: central coverage for `-fobjc-link-runtime` link job augmentation. Risk is strong dependency on SDK/deployment-version policy.

## `sources/llvm-project/clang/test/Driver/arm-aarch64-bitfield-flags.c`
Purpose: checks Arm-only acceptance/forwarding of `-faapcs-bitfield-width`, `-fno-aapcs-bitfield-width`, and `-faapcs-bitfield-load`, while AArch64 invocations are expected to fail. Integration role: option-gating test across related targets. Study note: the “not %clang ... | FileCheck” pattern on AArch64 means the interest is in the absence/presence of flags in the failing command output, not success.

## `sources/llvm-project/clang/test/Driver/arm-aarch64-multilib-invalid-arch.c`
Purpose: negative sanity test that invalid `-march` is rejected under multilib selection for both `arm-none-eabi` and `aarch64-none-elf`. Integration role: ensures multilib processing does not mask ordinary architecture validation. Risk is minimal.

## `sources/llvm-project/clang/test/Driver/arm-abi.c`
Purpose: documents default ARM ABI selection across environments (AAPCS, APCS-GNU, AAPCS-Linux), explicit `-mabi=` override behavior, and the fact that `-mabi` is accepted but unused for assembler inputs. Integration role: core driver policy coverage for target ABI inference. Study note: this is a good compact map of environment-to-ABI defaults visible at `-cc1 -target-abi`.

## `sources/llvm-project/clang/test/Driver/arm-alignment.c`
Purpose: exhaustive test for strict-align vs unaligned-access defaults and overrides on ARM and AArch64, including architecture-specific defaults, unsupported unaligned-access errors on v6M/v8M Baseline, and `-Wunaligned-access` emission when strict alignment is in force. Integration role: key driver option-policy suite for alignment handling. Risks are target-matrix complexity and reliance on exact feature/warning flag emission.

## `sources/llvm-project/clang/test/Driver/arm-arch-darwin.c`
Purpose: verifies Darwin-specific `-arch` handling overrides triple arch for ARM, while `-arch` is rejected on non-Darwin ARM/AArch64 targets. Integration role: small but important split between Apple-style arch selection and generic targets. Risk is diagnostic-string stability.

## `sources/llvm-project/clang/test/Driver/arm-bti-return-twice.c`
Purpose: checks that `-mno-bti-at-return-twice` adds target feature `+no-bti-at-return-twice` when branch protection `bti` is enabled, and that it is absent otherwise. Integration role: narrow regression test for a security-related Arm feature knob. Risk is only target-feature naming drift.

## `sources/llvm-project/clang/test/Driver/arm-cde.c`
Purpose: validates custom datapath extension feature parsing (`+cdecp0`..`+cdecp7`) on Armv8-M Mainline and Armv8.1-M Mainline, including coexistence with `+mve.fp`. Integration role: driver feature-suffix parsing coverage for Arm M-profile extensions. Study note: the file deliberately checks both presence of selected coprocessors and absence of the rest.

## `sources/llvm-project/clang/test/Driver/arm-cmse-cve-2021-35465.c`
Purpose: tests the CMSE mitigation toggle `-mfix-cmse-cve-2021-35465` / `-mno-fix-...`, including last-option-wins behavior and the requirement that it only be used with `-mcmse`. Integration role: security-fix option gating and target-feature emission coverage. Risk is limited to feature-name/diagnostic changes.

## `sources/llvm-project/clang/test/Driver/arm-compiler-rt.c`
Purpose: verifies compiler-rt builtins library naming/selection for multiple ARM environments: EABI, GNU EABI, hard/soft float variants, Windows, and Android. Integration role: runtime library resolution coverage, especially ensuring the correct static archive or import library name appears. Study note: the Android hard-float negative case still checks the builtins library path in the failing output, so it is partly an option-validation test too.
