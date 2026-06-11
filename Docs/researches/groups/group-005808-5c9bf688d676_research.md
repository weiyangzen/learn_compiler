## `sources/llvm-project/clang/test/Driver/darwin-header-search-libcxx.cpp`
Purpose: Darwin driver regression test for libc++ include path selection. Key config is `-stdlib=libc++`, `-ccc-install-dir`, `-isysroot/--sysroot`, and `-nostdinc*`; it checks toolchain-vs-sysroot precedence, missing-path diagnostics, and default-to-libc++ behavior on Darwin. Dependencies are lit `RUN`, `FileCheck`, and `Inputs/*` fake SDK/toolchain trees. Role: pins cc1 `-internal-isystem` emission; risk is brittle path text and option-precedence coupling. Study: compare with Darwin header search logic and suppression flags.

## `sources/llvm-project/clang/test/Driver/darwin-header-search-libstdcxx.cpp`
Purpose: verifies Darwin libstdc++ header discovery for multiple arch families. Important checks cover versioned include layouts (`4.2.1`, `4.0.0`), arch subdirs, and the warning emitted when headers are absent while ensuring no warning for `-stdlib=libc++` or `platform`. Dependencies: FileCheck plus SDK fixtures. Role: legacy standard library compatibility guard; risk is stale filesystem-layout assumptions. Study: note how simulator/device arch triples map into include subpaths.

## `sources/llvm-project/clang/test/Driver/darwin-header-search-system.cpp`
Purpose: tests Darwin system include search outside C++ stdlib handling. Key options are `-resource-dir`, `-isysroot/--sysroot`, `-nobuiltininc`, `-nostdlibinc`, `-nostdinc`, and `-ibuiltininc`, with ordering/override semantics explicitly covered. Dependencies are fake sysroots and FileCheck. Role: protects cc1 builtin/resource/system include assembly; risk is exact flag ordering and subtle last-option-wins semantics. Study: useful map of which flags drop `usr/local`, resource headers, or `usr/include`.

## `sources/llvm-project/clang/test/Driver/darwin-infer-simulator-sdkroot.c`
Purpose: checks SDKROOT-based inference of Darwin platform/environment for device vs simulator SDK names. Important symbols are inferred triples like `-apple-ios...-simulator` and linker min-version flags such as `-ios_simulator_version_min`; fixtures are temporary SDK directory names only. Role: guards SDK name parsing and arch-sensitive simulator inference. Risk: version/platform naming heuristics are easy to regress. Study: arm64 simulator cases are explicitly separated from x86_64.

## `sources/llvm-project/clang/test/Driver/darwin-invalid-os-versions.c`
Purpose: negative tests for invalid Darwin target OS version syntax embedded in `-target` or target variant. Important coverage includes iOS, watchOS, macOS, Mac Catalyst, visionOS, tvOS. Role: diagnostic contract for version parser; risk is any change to accepted version grammar/messages. Study: this complements range-based validation in other files.

## `sources/llvm-project/clang/test/Driver/darwin-invalid-version-range.c`
Purpose: validates rejection of out-of-range iOS deployment versions regardless of source: SDKROOT, `-isysroot`, `-target`, `-mtargetos`, or deployment env var. Important config is the embedded `SDKSettings.json` for a fabricated `iPhoneOS21.0.sdk`. Dependencies: `split-file`, JSON fixture, FileCheck. Role: ensures all deployment-version inference paths share validation. Risk: parser and SDKSettings integration can diverge. Study: the JSON shows which fields driver consults.

## `sources/llvm-project/clang/test/Driver/darwin-ld-dedup.c`
Purpose: tests when Darwin driver adds linker `-no_deduplicate`. Key threshold is `-mlinker-version=262`; explicit `-O0/-O1` and implicit compile+link `O0` enable it, while pure link or higher opts do not. Role: pins optimization-level-to-linker behavior. Risk: implicit optimization semantics and ld64-version gates are easy to mis-handle.

## `sources/llvm-project/clang/test/Driver/darwin-ld-demangle-lld.c`
Purpose: verifies Darwin always passes `-demangle` when `-fuse-ld=lld`. Dependencies are `Inputs/lld` and FileCheck. Role: small lld integration contract; risk is special-casing lld differently from ld64.

## `sources/llvm-project/clang/test/Driver/darwin-ld-demangle.c`
Purpose: ensures Darwin passes `-demangle` to sufficiently new host linkers. It is a minimal host-version behavior pin. Risk: host linker version detection changes can silently break symbol presentation.

## `sources/llvm-project/clang/test/Driver/darwin-ld-lto-lld.c`
Purpose: checks Darwin+l ld LTO object-path plumbing. Important flags are `-flto=full/thin` and emitted `-object_path_lto` names (`cc-*` vs `thinlto-*`). Role: linker temp-file contract for lld. Risk: filename conventions and LTO mode branching are brittle.

## `sources/llvm-project/clang/test/Driver/darwin-ld-lto.c`
Purpose: broader Darwin ld64 LTO coverage. Key behavior includes always passing `-lto_library`, mode-specific `-object_path_lto`, forwarding `-fglobal-isel`, disabling atexit-based global dtors for kext/freestanding, and stack-usage file naming. Dependencies are temp fake install dirs plus FileCheck. Role: major integration surface between driver, libLTO, and ld64. Risk: many version/feature-specific branches in one test.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-driverkit.c`
Purpose: tests DriverKit linker flag selection between legacy `-driverkit_version_min` and new `-platform_version`. Important thresholds are linker version 520 and SDK JSON presence/workaround behavior. Role: protects DriverKit platform encoding, including arm64/arm64e special handling. Risk: DriverKit version mapping is non-obvious and tightly coupled to SDK metadata.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-ios.c`
Purpose: checks Darwin iOS platform-version emission. Key split is old linker `-iphoneos_version_min` vs new/lld `-platform_version ios ...`; simulator gets `ios-simulator`. Role: platform ABI/linker CLI contract. Risk: simulator vs device naming and SDK-version propagation.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-maccatalyst.c`
Purpose: verifies Mac Catalyst always links with `-platform_version "mac catalyst"` and SDK mapping yields target SDK `13.1` from macOS 10.15 SDK. Role: Catalyst platform-name normalization check. Risk: SDK-to-Catalyst-version mapping is easy to regress.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-macos-requires-darwin.c`
Purpose: ensures Darwin/macOS host requirements still produce `-platform_version macos` even with nonexistent SDK paths. Dependencies: temp fake SDK dir, Darwin-only requirement. Role: fallback-platform inference guard. Risk: host-only behavior and inferred SDK version coupling.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-macos.c`
Purpose: exercises macOS linker version behavior, including arm64 minimum-version bump to 11.x, `darwin19` aliasing, no-SDK fallback, and explicit version preservation. Important split is old `-macosx_version_min` vs new `-platform_version`. Role: central regression coverage for modern Darwin platform-version logic. Risk: arch- and SDK-dependent normalization rules are subtle.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-target-version.c`
Purpose: checks “zippered” target + target-variant linker emission for macOS and Mac Catalyst. Important symbols are paired `-platform_version` entries and their order, with different behavior for old vs new linkers on arm64. Role: protects dual-platform linking metadata. Risk: variant inversion/order bugs are plausible.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-tvos.c`
Purpose: tvOS analogue of iOS platform-version tests. It distinguishes old `-tvos_version_min`, new `-platform_version tvos`, and simulator `tvos-simulator`. Role: ABI CLI coverage for tvOS. Risk: same device/simulator split issues as iOS.

## `sources/llvm-project/clang/test/Driver/darwin-ld-platform-version-watchos.c`
Purpose: watchOS platform-version coverage, including arm64/arm64e normalization to watchOS 26.x and simulator version bumps. It checks both old min-version flags and new `-platform_version`. Role: guards unusually complex watchOS arch/version mapping. Risk: arch-specific version rewriting is non-intuitive.

## `sources/llvm-project/clang/test/Driver/darwin-ld-pthread.c`
Purpose: ensures `-pthread` is ignored without warning on Darwin link steps. Role: unused-argument diagnostic contract. Risk: generic driver warning logic may accidentally fire.

## `sources/llvm-project/clang/test/Driver/darwin-ld-reexports.c`
Purpose: tests forwarding of Darwin reexport linker options in both modern and `-Xlinker` spellings. Important flags are `-reexport_framework`, `-reexport-l*`, `-reexport_library`, with a check against duplication. Role: linker argument passthrough guard. Risk: option parsing may duplicate or split arguments incorrectly.

## `sources/llvm-project/clang/test/Driver/darwin-ld-samplepgo.c`
Purpose: verifies Darwin LTO links propagate sample-profile use to the linker plugin via `-mllvm -sample-profile-file=...`, and that `-fno-profile-sample-use` suppresses it. Role: PGO/LTO integration contract. Risk: profile-use state can desynchronize between compile and link phases.

## `sources/llvm-project/clang/test/Driver/darwin-ld.c`
Purpose: large umbrella regression suite for Darwin linker command construction. Important areas include multi-arch linking/lipo, dsymutil triggering, platform min-version flags, demangling, CRT/runtime library selection, profiling/coverage libraries, export-dynamic, `-force_load`, framework/library variants, `-mlinker-version` parsing, and outline/debug/profile-related linker options. Dependencies are many temp objects plus `Inputs/resource_dir`. Role: broad end-to-end CLI contract for Darwin toolchain assembly. Risk: very brittle but high-value because it covers many legacy and ABI-sensitive branches; study by grouping behaviors rather than reading linearly.

## `sources/llvm-project/clang/test/Driver/darwin-mac-catalyst-32bit-not-supported.c`
Purpose: negative test that 32-bit Mac Catalyst targets are rejected. Role: enforces platform support boundary. Risk: target validation ordering changes could weaken or alter the diagnostic.

## `sources/llvm-project/clang/test/Driver/darwin-maccatalyst-error.c`
Purpose: checks invalid Mac Catalyst deployment versions in target triples are diagnosed. Role: version-floor validation for Catalyst. Risk: accepted-version rules must stay aligned with platform policy.

## `sources/llvm-project/clang/test/Driver/darwin-maccatalyst.c`
Purpose: validates normal Mac Catalyst target canonicalization, including default version when omitted (`ios-macabi`). Important output is normalized triple `x86_64-apple-ios13.1.0-macabi`. Role: target parser/canonicalizer regression guard.

## `sources/llvm-project/clang/test/Driver/darwin-max-type-align.c`
Purpose: tests Darwin default `-fmax-type-align=16`, explicit override, and disabling with `-fno-max-type-align`. Role: frontend flag default/override contract. Risk: target default changes would ripple into ABI-sensitive alignment behavior.

## `sources/llvm-project/clang/test/Driver/darwin-multiarch-arm.c`
Purpose: checks multi-arch ARM compile/link pipeline creation. Important outputs are per-arch cc1 triples, separate ld jobs, and final `lipo` merge. Role: fat-binary action graph regression test. Risk: phase/binding generation for Darwin fat binaries is complex.

## `sources/llvm-project/clang/test/Driver/darwin-opt-record-ld.c`
Purpose: verifies Darwin linker-plugin optimization remarks output naming and flags. Key config is `-fsave-optimization-record`, optional profile hotness/threshold, pass filters, output format/file, and multi-arch rejection of a single explicit file. Role: LTO remarks plumbing contract. Risk: output naming and fat-binary restrictions are easy to regress.

## `sources/llvm-project/clang/test/Driver/darwin-opt-record.c`
Purpose: tests compile-side optimization record file naming on Darwin, especially multi-arch suffixing and implicit dsymutil behavior even with `-g0`. Role: compile/link/debug side effect contract for saved remarks. Risk: interactions between `-fsave-optimization-record`, output naming, and debug info are subtle.

## `sources/llvm-project/clang/test/Driver/darwin-print-file-name.c`
Purpose: regression test for `-print-file-name` returning full runtime archive paths on Darwin platforms. Important outputs are `lib/darwin/libclang_rt.*.a`. Role: runtime library lookup contract. Risk: target OS spelling must not leak into runtime dir resolution.

## `sources/llvm-project/clang/test/Driver/darwin-print-libgcc-file-name.c`
Purpose: checks Darwin `-print-libgcc-file-name` maps to compiler-rt platform libraries across macOS, device, simulator, and sanitizer modes. Role: legacy GCC-style query API backed by compiler-rt selection. Risk: runtime basename mapping per platform must stay stable.

## `sources/llvm-project/clang/test/Driver/darwin-print-runtime-dir.c`
Purpose: regression test that `-print-runtime-dir` resolves to `lib/darwin` rather than a versioned OS subdir. Role: runtime directory canonicalization guard. Risk: target normalization regressions.

## `sources/llvm-project/clang/test/Driver/darwin-sanitizer-ld.c`
Purpose: validates Darwin sanitizer link flags and runtime dylib selection across macOS, iOS/tvOS/watchOS, simulators, and Mac Catalyst. Important checks are absence of stdlib injection, runtime dylib basename, and rpaths. Role: sanitizer runtime linking contract. Risk: per-platform runtime naming and rpath policies are ABI-sensitive.

## `sources/llvm-project/clang/test/Driver/darwin-sdk-version-maccatalyst.c`
Purpose: checks SDK-derived `-target-sdk-version=13.1` for Mac Catalyst targets using a macOS SDK. Role: Catalyst SDK-version mapping regression test. Risk: SDK metadata translation could drift.

## `sources/llvm-project/clang/test/Driver/darwin-sdk-version.c`
Purpose: verifies macOS `-target-sdk-version` extraction from SDKSettings, fallback inference from SDK path names, deployment-target inference from SDK JSON, and warning on broken/unparseable JSON. Dependencies include temp SDK dirs and edited JSON. Role: SDK metadata ingestion contract. Risk: parser errors or path-based fallback logic can change diagnostics and inferred versions.

## `sources/llvm-project/clang/test/Driver/darwin-sdk-vs-os-version.c`
Purpose: ensures inferred deployment version from SDK never exceeds system-derived target version for generic Darwin targets. Role: prevents overly new macOS triples from SDK name/metadata alone. Risk: host/system fallback logic is easy to misapply.

## `sources/llvm-project/clang/test/Driver/darwin-sdk-with-prefix.c`
Purpose: shows SDK compatibility comes from `SDKSettings.json`, not directory basename. It checks that an iPhone SDK copied under a `MacOSX...sdk` name still drives iOS inference and warns only for incompatible explicit targets. Role: SDK identification behavior pin. Risk: directory-name heuristics must not override metadata.

## `sources/llvm-project/clang/test/Driver/darwin-sdkroot.c`
Purpose: tests `SDKROOT` as default `-isysroot` on Darwin, with rejection for nonexistent paths or `/`, and deployment-target/triple inference from SDKROOT naming. Role: environment-variable integration contract. Risk: path validation and SDK name parsing are shared with many Darwin flows.

## `sources/llvm-project/clang/test/Driver/darwin-simulator-macro.c`
Purpose: verifies simulator deployment options define `__APPLE_EMBEDDED_SIMULATOR__` regardless of spelling (`mios`, `miphonesimulator`, `mtvos`, `mwatchos`, etc.). Role: preprocessor ABI surface for simulator builds. Risk: alias options must stay normalized.

## `sources/llvm-project/clang/test/Driver/darwin-static-lib.c`
Purpose: checks `--emit-static-lib` on Darwin uses `libtool -static -D -no_warning_for_no_symbols` and respects `-o`. Role: static-library output pipeline regression test. Risk: tool selection and default output naming.

## `sources/llvm-project/clang/test/Driver/darwin-stdlib-dont-pass-in-c.c`
Purpose: ensures `-stdlib=` is not forwarded to cc1 for C compilations on Darwin. Role: language-sensitive option forwarding guard. Risk: generic stdlib handling must stay C++-only.

## `sources/llvm-project/clang/test/Driver/darwin-stdlib.cpp`
Purpose: complementary C++ test for explicit `-stdlib=libc++/libstdc++` forwarding and absence when unspecified. Role: cc1 standard-library option contract on Darwin. Risk: defaults vs explicit forwarding must remain distinct.

## `sources/llvm-project/clang/test/Driver/darwin-target-variant-sdk-version.c`
Purpose: tests SDK version emission for both primary Darwin target and `-darwin-target-variant`, including swapped primary/variant roles. Important outputs are paired `-target-sdk-version` and `-darwin-target-variant-sdk-version`. Role: zippered build metadata contract. Risk: version attribution to the wrong side.

## `sources/llvm-project/clang/test/Driver/darwin-target-variant.c`
Purpose: validates compile-side `-darwin-target-variant` handling for multi-arch and inverted Catalyst/macOS cases, plus unused/redundant/incorrect diagnostics. Important symbols are `-darwin-target-variant-triple` and exact target canonicalization. Role: front-end action graph and diagnostic guard for zippered binaries. Risk: matching variants to the right arch is subtle.

## `sources/llvm-project/clang/test/Driver/darwin-verify-debug.c`
Purpose: checks Darwin `--verify-debug-info` phase insertion and bindings, including multi-arch dsymutil then verify-debug steps and output name derivation. Role: driver phase/binding regression coverage. Risk: debug verification should only run when needed and after dsymutil.

## `sources/llvm-project/clang/test/Driver/darwin-version.c`
Purpose: very broad Darwin target/deployment version canonicalization suite across macOS, iOS, tvOS, watchOS, DriverKit, environment vars, SDK influence, simulator inference, override warnings, target-with-version precedence, and upper-bound validation. Role: main behavioral spec for Darwin triple/version resolution. Risk: extremely broad and brittle, but central to target normalization correctness; study by separating sources of version input: target, `-m*version-min`, env, SDK, arch.

## `sources/llvm-project/clang/test/Driver/darwin-warning-options.c`
Purpose: ensures Darwin always enables `-Wundef-prefix=TARGET_OS_` and promotes it to error. Role: platform-specific warning policy pin for Apple target macros. Risk: warning-default tables can silently drift.

## `sources/llvm-project/clang/test/Driver/darwin-xarch.c`
Purpose: tests `-Xarch_<arch>` scoping for compile and link arguments on multi-arch Darwin builds. Important checks show per-arch deployment mins and preprocessor defines only hit matching cc1/ld jobs. Role: arch-filtered option forwarding contract. Risk: multi-arch option routing bugs are common.

## `sources/llvm-project/clang/test/Driver/darwin-zippered-target-version.c`
Purpose: linker-side companion to target-variant tests, verifying old-linker min-version flags for zippered macOS/Catalyst outputs. Role: dual-platform linker CLI contract pre-`-platform_version`. Risk: missing variant flags or wrong order per arch.

## `sources/llvm-project/clang/test/Driver/debug-comp-dir.S`
Purpose: checks `-g` causes driver to pass `-fdebug-compilation-dir` matching cwd for assembly inputs too. Role: debug provenance contract. Risk: cwd handling differs by file type and phase.

## `sources/llvm-project/clang/test/Driver/debug-default-version.c`
Purpose: tests `-fdebug-default-version` interaction with explicit `-gdwarf-*`, generic `-g`, assembler inputs, and MSVC codeview defaults. Role: default DWARF-version selection contract. Risk: target-specific defaults and explicit overrides can conflict.

## `sources/llvm-project/clang/test/Driver/debug-main-file.S`
Purpose: verifies integrated assembler debug path includes `main-file-name` when saving temps with `-g`. Role: debug metadata completeness check for asm. Risk: assembly pipeline often diverges from C/C++ handling.

## `sources/llvm-project/clang/test/Driver/debug-options-aranges.c`
Purpose: ensures LTO links forward `-gdwarf-aranges` as linker plugin option `-generate-arange-section`. Role: debug-option propagation to LTO backends. Risk: compile-only debug flags may be dropped at link time.

## `sources/llvm-project/clang/test/Driver/debug-options-as.c`
Purpose: assembler-focused debug flag coverage, including `-g` handling, MSVC suppression of DWARF, `-gdwarf64` constraints, and ordering of `-gdwarf-N`. Role: cc1as option mapping/validation contract. Risk: assembler path differs from cc1 and has its own feature restrictions.

## `sources/llvm-project/clang/test/Driver/debug-options-embed-source.c`
Purpose: validates `-gembed-source` is only accepted with DWARFv5 and can be negated. Role: debug-format feature gating. Risk: easy to accept unsupported combinations silently.

## `sources/llvm-project/clang/test/Driver/debug-options.c`
Purpose: large cross-target spec for debug-info-kind, debugger tuning, DWARF version defaults, pubnames, modules, strict dwarf, ranges-base, template/debug-type options, macro info, DWARF64, directory-asm behavior, and many override interactions. Role: primary driver contract for debug-related CLI lowering. Risk: huge combinatorial surface with target-specific defaults; study by grouping into defaults, negations, target-specific exceptions, and feature gates.

## `sources/llvm-project/clang/test/Driver/debug-pass-structure.c`
Purpose: checks `-fdebug-pass-structure` prints pass nesting/indentation without analysis noise. Dependency is asserts-enabled build. Role: driver/frontend debug output contract for pass manager introspection. Risk: textual output format is fragile.

## `sources/llvm-project/clang/test/Driver/debug-prefix-map.S`
Purpose: verifies `-fdebug-prefix-map` and `-ffile-prefix-map` reach `cc1as`. Role: assembler-side reproducible-builds option forwarding. Risk: assembler path can drop source-level mapping options.

## `sources/llvm-project/clang/test/Driver/debug-prefix-map.c`
Purpose: validates syntax and forwarding for debug/macro/coverage/file prefix-map options, including `=` in replacement and empty replacement. Role: reproducible-build option parsing contract. Risk: parser must split on first `=` only.

## `sources/llvm-project/clang/test/Driver/debug-unsupported.c`
Purpose: ensures unsupported debug format flags (`-gstabs`, `-gcoff`, `-gxcoff`, etc.) are rejected. Role: diagnostic coverage for non-supported debug formats. Risk: unknown-option handling could become inconsistent.

## `sources/llvm-project/clang/test/Driver/default-denormal-fp-math.c`
Purpose: checks target defaults for denormal FP math, showing most targets omit the flag while PS4 defaults to `preserve-sign`. Role: target-default floating-point semantic contract. Risk: backend default changes could surface as driver regressions.

## `sources/llvm-project/clang/test/Driver/default-image-name.c`
Purpose: verifies default executable output naming by platform: `a.out` on Linux, `a.exe` on Windows. Role: basic driver UX contract. Risk: target normalization affecting output suffix.

## `sources/llvm-project/clang/test/Driver/default-toolchain.c`
Purpose: checks target rewriting from multilib flags (`-m64`) and Darwin `-arch` overriding the base target. Role: final toolchain target selection contract. Risk: arch vs target precedence bugs.

## `sources/llvm-project/clang/test/Driver/defsym.s`
Purpose: tests `-Wa,-defsym` parsing for integrated and external assemblers, plus error cases. Important distinction is `--defsym` vs `-defsym` spelling passed through. Role: assembler-option validation and forwarding. Risk: malformed integer/value parsing.

## `sources/llvm-project/clang/test/Driver/denormal-fp-math.c`
Purpose: validates explicit `-fdenormal-fp-math=` values, default omission for IEEE, and rejection of invalid forms. Role: frontend floating-point option lowering/validation. Risk: paired-value rendering and alias parsing.

## `sources/llvm-project/clang/test/Driver/dfsan.c`
Purpose: simple end-to-end check that `-fsanitize=dataflow` triggers DFSan IR instrumentation (`__dfsan`). Role: sanitizer pass enablement smoke test. Risk: pass pipeline changes could silently drop instrumentation.

## `sources/llvm-project/clang/test/Driver/diagnostics.c`
Purpose: checks unused-command-line-argument diagnostics, suppression via `-Wno-unused-command-line-argument`, `-Qunused-arguments`, and no-unused-arguments regions, plus clang-cl behavior. Role: driver diagnostic-policy contract. Risk: context-sensitive unused-arg detection is easy to over/under-report.

## `sources/llvm-project/clang/test/Driver/disable-llvm.c`
Purpose: tests special driver handling of `-disable-llvm-passes` and legacy spellings, while leaving plain `-mllvm -disable-llvm-passes` untouched. Role: cc1-vs-mllvm option routing contract. Risk: historical aliases and direct cc1 options can be confused.

## `sources/llvm-project/clang/test/Driver/dragonfly.c`
Purpose: covers DragonFly BSD link command construction, sysroot-based CRT/library search, relocatable `-r` suppression of default link pieces, and forwarding of `-s/-t`. Role: non-Darwin platform linker contract. Risk: path layouts and GCC libdir assumptions are platform-specific.

## `sources/llvm-project/clang/test/Driver/driver-only.c`
Purpose: verifies `-fdriver-only` prints or suppresses jobs appropriately, respects errors, and does not execute cc1 outputs. Role: dry-run behavior contract. Risk: phase emission vs execution separation.

## `sources/llvm-project/clang/test/Driver/driverkit-arm64.c`
Purpose: checks default DriverKit arm64 CPU selection (`apple-a7`). Role: target CPU default pin. Risk: backend default retuning would affect codegen ABI/perf.

## `sources/llvm-project/clang/test/Driver/driverkit-arm64e.c`
Purpose: checks default DriverKit arm64e CPU selection (`apple-a12`). Role: target CPU default pin for arm64e. Risk: same as above.

## `sources/llvm-project/clang/test/Driver/driverkit-armv7k.s`
Purpose: assembler-side DriverKit test for armv7k CPU default (`cortex-a7`). Role: non-C/C++ driver path coverage for DriverKit. Risk: assembler triple handling must match C-family handling.

## `sources/llvm-project/clang/test/Driver/driverkit-cplusplus.cpp`
Purpose: confirms DriverKit defaults to C++17 (`__cplusplus == 201703L`). Role: language-standard default policy guard. Risk: default standard drift would affect source compatibility.

## `sources/llvm-project/clang/test/Driver/driverkit-exceptions.cpp`
Purpose: verifies DriverKit does not enable exceptions by default but honors user `-fexceptions`. Role: default language-feature policy. Risk: accidental enablement changes ABI/runtime expectations.

## `sources/llvm-project/clang/test/Driver/driverkit-framework.c`
Purpose: checks implicit linking of the `DriverKit` framework and suppression with `-nodriverkitlib`. Role: DriverKit runtime/framework auto-link contract. Risk: default framework injection can be unintentionally removed or duplicated.

## `sources/llvm-project/clang/test/Driver/driverkit-path.c`
Purpose: tests DriverKit library/framework search path behavior across ld64 versions and C++ include/framework header search inside DriverKit SDK layout. Important threshold is linker `605.1`. Role: DriverKit sysroot integration contract. Risk: old/new linker compatibility paths and DriverKit-specific sysroot subpaths.

## `sources/llvm-project/clang/test/Driver/driverkit-rtti.cpp`
Purpose: checks DriverKit defaults to `-fno-rtti`. Role: default C++ ABI/runtime policy. Risk: RTTI default changes would impact binary size and semantics.

## `sources/llvm-project/clang/test/Driver/driverkit-target-cpu.c`
Purpose: checks x86_64 DriverKit default CPU is `nehalem`. Role: target tuning default pin. Risk: same tuning-drift concern.

## `sources/llvm-project/clang/test/Driver/dumpmachine.c`
Purpose: verifies `-dumpmachine` prints the normalized final target triple, including multilib effect on x86_64 `-m32`. Role: GCC-compat query behavior. Risk: triple normalization changes visible to build systems.

## `sources/llvm-project/clang/test/Driver/dyld-prefix.c`
Purpose: tests `--dyld-prefix` rewrites dynamic linker paths for Linux 32-bit, 64-bit, and x32 targets. Role: linker path construction contract. Risk: target-specific loader basenames and optional triple subpaths.

## `sources/llvm-project/clang/test/Driver/dynamic-linker.c`
Purpose: checks when Linux links include `-dynamic-linker` and when `-shared`/`-static` suppress it, plus `-rdynamic` export behavior. Role: linker-mode command construction contract. Risk: default link mode and flag interactions.

## `sources/llvm-project/clang/test/Driver/eabi.c`
Purpose: validates `-meabi` accepted values (`4`, `5`, `gnu`) and rejects unknowns. Role: target ABI option parsing. Risk: input validation only, but used by build systems.

## `sources/llvm-project/clang/test/Driver/elfiamcu-header-search.c`
Purpose: ensures `elfiamcu` target does not search host `/usr/include` or `/usr/local/include`. Role: bare-metal header isolation guard. Risk: host contamination in cross builds.

## `sources/llvm-project/clang/test/Driver/embed-bitcode-wasm.c`
Purpose: checks WebAssembly objects built with `-fembed-bitcode` contain `.llvmbc` and `.llvmcmd` sections. Dependencies: `llvm-readobj`. Role: bitcode embedding artifact test. Risk: section naming/layout regressions.

## `sources/llvm-project/clang/test/Driver/embed-bitcode.c`
Purpose: broad `-fembed-bitcode` pipeline test covering compile staging, save-temps, LTO interaction, marker mode, linker `-bitcode_bundle`, linker-version-dependent `bitcode_process_mode`, and iOS minimum-version restrictions. Role: main embed-bitcode driver contract. Risk: many phase-specific behaviors and Apple-platform gates.

## `sources/llvm-project/clang/test/Driver/embed-bitcode.s`
Purpose: assembler-path coverage for `-fembed-bitcode` and marker mode on Darwin, including emitted `__LLVM,__asm` section. Role: asm parity with C-family bitcode embedding. Risk: cc1as support drifting from cc1.

## `sources/llvm-project/clang/test/Driver/emit-reproducer.c`
Purpose: checks crash/error reproducer emission policy under `-gen-reproducer=*` and `-fno-crash-diagnostics`, for fatal crashes, ordinary errors, and success. Dependencies include response files and `%crash_opt`. Role: diagnostic artifact policy contract. Risk: mode semantics and emitted notes are user-visible tooling behavior.

## `sources/llvm-project/clang/test/Driver/empty_arg.c`
Purpose: verifies an empty filename argument is diagnosed as `no such file or directory: ''`. Role: argument parsing edge-case guard. Risk: shell/driver boundary cases.

## `sources/llvm-project/clang/test/Driver/emulated-tls.cpp`
Purpose: tests target-default and explicit `-f[no-]emulated-tls` forwarding plus LTO plugin propagation. Important targets are Android, Cygwin, OpenBSD defaults, and Linux/OpenBSD LTO. Role: TLS model selection contract across compile and link. Risk: target defaults and plugin option emission can diverge.

## `sources/llvm-project/clang/test/Driver/endian.c`
Purpose: validates unsupported `-mbig-endian/-mlittle-endian` handling on x86_64 and last-option-wins diagnostics. Role: target option validation edge case. Risk: conflicting-option error ordering.

## `sources/llvm-project/clang/test/Driver/entry.s`
Purpose: guards against misparsing `-export-dynamic` as an `-e` entry option on Linux. Role: option lexing/ambiguity regression test. Risk: short-option parsing mistakes.

## `sources/llvm-project/clang/test/Driver/env.c`
Purpose: ensures driver can construct Linux link commands with minimal environment, relying on `LD_LIBRARY_PATH` preservation and ignoring empty `PATH`. Role: environment robustness for tool discovery/link assembly. Risk: hidden env dependencies creeping into the driver.

## `sources/llvm-project/clang/test/Driver/eval-method-with-unsafe-math.c`
Purpose: negative tests for incompatible use of strict FP eval method with unsafe-math knobs like `fapprox-func`, `mreassociate`, and `freciprocal-math`. Role: frontend option conflict diagnostics. Risk: strict-FP mode must reject optimization flags consistently.

## `sources/llvm-project/clang/test/Driver/experimental-late-parse-attributes.c`
Purpose: verifies `-fexperimental-late-parse-attributes` forwarding and last-option-wins disablement. Role: experimental frontend flag plumbing. Risk: easy to accidentally enable by default.

## `sources/llvm-project/clang/test/Driver/experimental-library-flag.cpp`
Purpose: checks `-fexperimental-library` reaches cc1 and links `-lc++experimental` only when using libc++ and not `-nostdlib++`. It also covers FreeBSD behavior. Role: library-selection policy for experimental libc++ components. Risk: stdlib detection/linker flag emission mismatch.

## `sources/llvm-project/clang/test/Driver/extend-variable-liveness.c`
Purpose: validates `-fextend-variable-liveness` modes (`none/this/all`) and default enablement at `-Og`. Role: debug/codegen quality option plumbing. Risk: optimization-level defaults changing silently.

## `sources/llvm-project/clang/test/Driver/extract-api-multiheader-kind-diag.h`
Purpose: negative test for `-extract-api` requiring consistent header input kinds across multiple headers. Role: API extraction input validation. Risk: mixed-language header handling ambiguity.

## `sources/llvm-project/clang/test/Driver/extract-api-multiheader.h`
Purpose: checks multi-header `-extract-api` phase graph: separate preprocessors feeding one `api-extractor` action. Role: driver phase construction contract for API extraction. Risk: action graph could accidentally serialize into multiple extractors.

## `sources/llvm-project/clang/test/Driver/extract-api-unknown-ignore-diag.h`
Purpose: ensures nonexistent file in `--extract-api-ignores=` is a fatal error. Role: API extraction auxiliary-file validation. Risk: poor diagnostics or silent ignore.

## `sources/llvm-project/clang/test/Driver/extract-api.h`
Purpose: single-header baseline for `-extract-api` phase creation. Role: minimal phase-graph contract. Risk: changes to input typing or extractor staging.

## `sources/llvm-project/clang/test/Driver/falign-loops.c`
Purpose: validates accepted `-falign-loops` values, omission for `0`, power-of-two requirement, and integral parsing. Role: frontend optimization-option parser test. Risk: value validation edge cases.

## `sources/llvm-project/clang/test/Driver/fallow-runtime-check-skip-hot-cutoff.c`
Purpose: smoke test that `-fallow-runtime-check-skip-hot-cutoff=1.0` is forwarded. Role: simple option-plumbing coverage for runtime-check skipping heuristics. Risk: low; mostly parser/forwarding.

## `sources/llvm-project/clang/test/Driver/fassume-unique-vtables.cpp`
Purpose: checks `-fno-assume-unique-vtables` forwarding and that later `-fassume-unique-vtables` cancels it. Role: last-option-wins plumbing for C++ devirtualization semantics. Risk: flag inversion handling.

## `sources/llvm-project/clang/test/Driver/fast-math.c`
Purpose: exhaustive driver mapping test from GCC-style FP flags to cc1 options: no-infs/nans, finite-math-only, reassociation, reciprocal, denormals, errno, trapping, contract mode, complex range, fast-math umbrella, target defaults, and strict float-cast overflow. Role: principal specification of floating-point CLI lowering. Risk: extremely combinatorial and order-sensitive; study by following umbrella flags (`-ffast-math`, `-funsafe-math-optimizations`) and then exceptions/negations.

## `sources/llvm-project/clang/test/Driver/fat-archive-unbundle-ext.c`
Purpose: checks offload fat archive unbundling preserves original member file extension when extracting device archives and emits no warnings. Dependencies: `clang-offload-bundler`, `llvm-ar`. Role: offload archive tooling contract. Risk: archive member renaming/extensions can break downstream tooling.

## `sources/llvm-project/clang/test/Driver/fat-lto-objects.c`
Purpose: tests `-ffat-lto-objects` across compile modes (`-c`, `-S`, `-emit-llvm`), enable/disable interaction with `-flto`, unused-arg behavior under `-fdriver-only`, and lld `--fat-lto-objects` forwarding. Role: fat-LTO object pipeline contract. Risk: compile-mode-specific staging and linker cooperation.

## `sources/llvm-project/clang/test/Driver/fatal-warnings.c`
Purpose: verifies `-Wa,--fatal-warnings` maps to `-massembler-fatal-warnings` and makes assembler warnings fatal. Role: assembler diagnostic escalation plumbing. Risk: integrated assembler vs driver-option passthrough mismatch.

## `sources/llvm-project/clang/test/Driver/fbasic-block-sections.c`
Purpose: validates `-fbasic-block-sections` values (`none`, `all`, `list=`, deprecated `labels`) across targets, including unsupported-target diagnostics and CUDA host-only forwarding. Role: code-layout instrumentation option contract. Risk: target support matrix and host/device routing.

## `sources/llvm-project/clang/test/Driver/fbinutils-version.c`
Purpose: tests parsing/forwarding of `-fbinutils-version`, including `none`, numeric versions, and rejection of invalid/zero forms. Role: backend capability-version signaling option parser. Risk: version grammar edge cases.

## `sources/llvm-project/clang/test/Driver/fcomment-block-commands.c`
Purpose: simple forwarding test for `-fcomment-block-commands=` and omission by default. Role: documentation-comment parsing option plumbing. Risk: low.

## `sources/llvm-project/clang/test/Driver/fcs-profile-generate.c`
Purpose: validates context-sensitive profile generation option `-fcs-profile-generate`, its interaction with `-fprofile-use`, optional output dir, degradation mode without profile use, and conflict with `-fprofile-generate`. Role: profile instrumentation mode selection contract. Risk: mutually exclusive instrumentation modes.

## `sources/llvm-project/clang/test/Driver/fdefine-target-os-macros.c`
Purpose: extensive test for `-fdefine-target-os-macros` default-on for Darwin, optional use on non-Darwin, and the full matrix of emitted `TARGET_OS_*` macros across Apple OS families plus Windows/Linux/Unix/Firmware. Role: preprocessor platform macro contract. Risk: user-visible macro ABI; study as a truth table for platform/environment normalization.

## `sources/llvm-project/clang/test/Driver/fdiagnostics-format-sarif.cpp`
Purpose: checks `-fdiagnostics-format=sarif` emits instability warnings, case-insensitively. Role: diagnostic-format policy contract. Risk: warning text/flag name stability.

## `sources/llvm-project/clang/test/Driver/fdiagnostics-show-option.c`
Purpose: verifies `-fdiagnostics-show-option` is default and `-fno-diagnostics-show-option` is forwarded when requested last. Role: diagnostic rendering option default. Risk: last-option-wins handling.

## `sources/llvm-project/clang/test/Driver/fdirect-access-external-data.c`
Purpose: tests target- and PIC-mode-dependent defaults/overrides for `-fdirect-access-external-data`, with loongarch as the notable non-default case. Role: codegen relocation-model policy plumbing. Risk: target defaults tied to ABI/linker expectations.

## `sources/llvm-project/clang/test/Driver/fembed-bitcode.c`
Purpose: ensures `-fembed-bitcode=all` does not disturb other target properties or inject debug-compilation-dir noise across x86_64, armv7, arm64, Hexagon, and wasm; notable checks include target ABI and wasm atomics under `-pthread`. Role: regression guard around bitcode embedding side effects. Risk: incidental flag changes in cc1 output.

## `sources/llvm-project/clang/test/Driver/femit-dwarf-unwind.c`
Purpose: object-level test that `-femit-dwarf-unwind=no-compact-unwind` suppresses FDE generation on Darwin objects even with non-canonical compact unwind enabled. Dependencies: `llvm-objdump`. Role: unwind/debug section emission contract. Risk: object metadata policy changes.

## `sources/llvm-project/clang/test/Driver/femit-dwarf-unwind.s`
Purpose: assembler analogue of the previous test, using explicit `.cfi_*` directives. Role: ensures cc1as path honors the same unwind-emission policy. Risk: divergence between assembler and C-family compilation paths.
