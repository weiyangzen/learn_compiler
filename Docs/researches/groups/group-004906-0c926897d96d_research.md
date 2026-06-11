## `sources/llvm-project/clang/lib/Driver/ToolChains/MinGW.cpp`
- Purpose: implements Clang’s MinGW-specific assembler, linker, sysroot/GCC discovery, include path setup, and target defaults.
- Important symbols: `tools::MinGW::Assembler::ConstructJob`, `tools::MinGW::Linker::ConstructJob`, `AddLibGCC`, `findGccLibDir`, `findGcc`, `findClangRelativeSysroot`, `adjustTriple`, `fixTripleArch`.
- Dependencies: heavily uses generic driver helpers from `CommonArgs.h`, GNU toolchain pieces, `llvm::Triple`, VFS/path APIs, sanitizer/LTO/runtime helpers, and CUDA/ROCm detectors through the owning toolchain.
- Integration role: converts driver args into GNU `as`/`ld` command lines; decides CRT startup/end objects, libgcc vs compiler-rt, MinGW/MSVCRT/system libs, Windows subsystem/emulation mode, and C/C++/Fortran/sanitizer runtime linkage.
- Risks: path detection is heuristic and distro-layout-sensitive; arch/triple rewriting can silently change lookup behavior; sized-deallocation workaround and MinGW CRT ordering are subtle ABI/linker-compatibility points.
- Study notes: pay attention to `Base`/`SubdirName`/`GccLibDir` state, duplicate `AddLibGCC` insertion for shared vs static link closure, and the split between compile-time target options (`-cfguard`, `-fno-use-init-array`) and link-time flags.

## `sources/llvm-project/clang/lib/Driver/ToolChains/MinGW.h`
- Purpose: declares MinGW assembler/linker tool classes and the `toolchains::MinGW` driver integration surface.
- Important symbols: `tools::MinGW::Assembler`, `tools::MinGW::Linker`, `toolchains::MinGW`, `fixTripleArch`, `findGccLibDir`, `NativeLLVMSupport`.
- Dependencies: derives from `Tool` and `ToolChain`, includes GNU/CUDA/ROCm support types, and stores `Generic_GCC::GCCVersion`.
- Integration role: exposes the MinGW overrides used by the driver for runtime lib selection, exception model, system/C++ includes, PIC/unwind defaults, and offload include forwarding.
- Risks: much of the real behavior depends on private string state (`Base`, `Ver`, `SubdirName`, `TripleDirName`), so constructor initialization order and discovery success are critical.
- Study notes: read alongside `MinGW.cpp`; the header shows the long-lived per-toolchain state that later drives include/lib lookup.

## `sources/llvm-project/clang/lib/Driver/ToolChains/MipsLinux.cpp`
- Purpose: defines a Linux-derived MIPS toolchain variant that prefers LLVM components and a sysrooted libc++ flow.
- Important symbols: `MipsLLVMToolChain` ctor, `computeSysRoot`, `GetCXXStdlibType`, `addLibCxxIncludePaths`, `AddCXXStdlibLibArgs`, `getCompilerRT`.
- Dependencies: `Linux` base class, MIPS ABI helpers from `Arch/Mips.h`, multilib detection via `findMIPSMultilibs`, filesystem/path helpers.
- Integration role: selects multilibs, rewrites library search to `sysroot/usr/lib<abi-suffix>`, forces libc++, and constructs compiler-rt paths under resource-dir plus multilib OS suffix.
- Risks: only libc++ is accepted; compiler-rt naming hardcodes `"mips"` in the basename, so nonstandard packaging or arch naming mismatches could break runtime lookup.
- Study notes: the key design is “multilib-selected sysroot first, GCC only as optional runtime-lib default”; compare `GetDefaultRuntimeLibType` in the header.

## `sources/llvm-project/clang/lib/Driver/ToolChains/MipsLinux.h`
- Purpose: declares the LLVM-oriented MIPS/Linux toolchain API.
- Important symbols: `MipsLLVMToolChain`, overrides for system includes, C++ stdlib type/libs, compiler-rt path computation, sysroot computation, default linker/runtime selection.
- Dependencies: extends `Linux`, relies on inherited GCC installation detection for `GetDefaultRuntimeLibType`.
- Integration role: advertises `ld.lld` as default and switches between `libgcc` and `compiler-rt` depending on whether a GCC install is detected.
- Risks: small surface, but it assumes callers accept a libc++-only toolchain contract.
- Study notes: the header is a concise map of what differs from generic Linux: sysrooting, runtime selection, and libc++ enforcement.

## `sources/llvm-project/clang/lib/Driver/ToolChains/NetBSD.cpp`
- Purpose: implements NetBSD-specific GNU assembler/linker command construction plus include/library policy.
- Important symbols: `netbsd::Assembler::ConstructJob`, `netbsd::Linker::ConstructJob`, `NetBSD` ctor, `GetDefaultCXXStdlibType`, `GetExceptionModel`, `getSupportedSanitizers`.
- Dependencies: arch helpers for ARM/MIPS/SPARC, generic ELF/GNU driver helpers, sanitizer/XRay/OpenMP/Fortran runtime helpers, VFS.
- Integration role: maps triples/ABI/env to assembler flags and linker emulations, selects crt objects, dynamic linker path, per-arch library subdirs, and libc++ vs libstdc++ defaults.
- Risks: ABI-sensitive branches for ARM and MIPS are easy to regress; `useLibgcc` is arch-gated and affects unwinding/runtime link semantics; library path setup assumes NetBSD’s multi-ABI directory conventions.
- Study notes: the constructor’s `getFilePaths()` setup and the linker’s emulation switch are the main NetBSD-specific policy points.

## `sources/llvm-project/clang/lib/Driver/ToolChains/NetBSD.h`
- Purpose: declares NetBSD assembler/linker tool wrappers and the `NetBSD` toolchain overrides.
- Important symbols: `tools::netbsd::Assembler`, `tools::netbsd::Linker`, `toolchains::NetBSD`.
- Dependencies: extends `Generic_ELF`; exposes include-path, exception-model, sanitizer, unwind, and tool-builder overrides.
- Integration role: records NetBSD defaults such as no `math errno`, non-fragile ObjC ABI, asynchronous unwind tables, and target-specific linker/assembler builders.
- Risks: header-level defaults hide meaningful behavior in `NetBSD.cpp`, especially default stdlib and sanitizer support split by arch.
- Study notes: useful as a checklist of what NetBSD customizes versus generic ELF.

## `sources/llvm-project/clang/lib/Driver/ToolChains/OHOS.cpp`
- Purpose: implements the OpenHarmony/OHOS ELF toolchain, especially multiarch/multilib path selection, libc++/compiler-rt policy, and hardened linker defaults.
- Important symbols: `findOHOSMuslMultilibs`, `findOHOSMultilibs`, `OHOS::getMultiarchTriple`, ctor, `computeSysRoot`, `getRuntimePaths`, `getDynamicLinker`, `addExtraOpts`, `getCompilerRT`.
- Dependencies: ARM float-ABI helpers, generic ELF helpers, multilib APIs, VFS/path APIs, profiler hook naming via `InstrProf`.
- Integration role: chooses multilibs from CPU/FPU/float ABI, resolves sysroot and runtime dirs, wires libc++/compiler-rt only, emits musl dynamic linker names, and adds linker hardening flags like `-z now`, `-z relro`, build-id, dtags, and page size policy.
- Risks: many path conventions are OHOS-packaging-specific; `computeSysRoot` can collapse to empty string; supported sanitizer list is broad but comments indicate incomplete TSAN/HWASAN coverage.
- Study notes: this file is mostly path and policy plumbing; the interesting bits are multilib flag synthesis and how resource-dir runtimes are preferred over sysroot libs.

## `sources/llvm-project/clang/lib/Driver/ToolChains/OHOS.h`
- Purpose: declares the OHOS toolchain interface and its default behavior.
- Important symbols: `OHOS`, `GetRuntimeLibType`, `GetCXXStdlibType`, `computeSysRoot`, `getDynamicLinker`, `getCompilerRT`, `addExtraOpts`, `getRuntimePaths`.
- Dependencies: extends `Generic_ELF`, uses `tools::gnutools::{Linker,Assembler}` as builders.
- Integration role: sets native LLVM support, compiler-rt/libc++ defaults, PIE default true, unwind default to compiler-rt, and exposes OHOS-specific runtime/include/lib path hooks.
- Risks: `SelectedMultilib` is private state depended on by multiple path-building methods; bad selection affects most runtime paths.
- Study notes: header makes clear that OHOS is closer to a custom Linux-like ELF target than a reuse of `Linux` proper.

## `sources/llvm-project/clang/lib/Driver/ToolChains/OpenBSD.cpp`
- Purpose: provides OpenBSD assembler/linker jobs and OpenBSD-specific library/include/runtime behavior.
- Important symbols: `openbsd::Assembler::ConstructJob`, `openbsd::Linker::ConstructJob`, `OpenBSD` ctor, `AddCXXStdlibLibArgs`, `getCompilerRT`, `getDefaultUnwindTableLevel`.
- Dependencies: ARM/MIPS/SPARC helpers, sanitizer/XRay/OpenMP/Fortran/LTO helpers, VFS/path APIs.
- Integration role: sets startup objects and dynamic linker, enforces OpenBSD PIE/profiling behaviors, selects profiling variants of crt/libm/libc/libpthread/libc++ libs, and prefers `/usr/lib/libcompiler_rt.a` for builtins when present.
- Risks: profiling mode changes many library names; no-startfiles/defaultlibs interactions are subtle; sanitizer deps intentionally add builtins manually in some paths.
- Study notes: the file is notable for base-system integration rather than compiler-rt purity, and for profiling-aware library selection.

## `sources/llvm-project/clang/lib/Driver/ToolChains/OpenBSD.h`
- Purpose: declares OpenBSD tool classes and toolchain defaults.
- Important symbols: `OpenBSD`, `tools::openbsd::Assembler`, `tools::openbsd::Linker`.
- Dependencies: `Generic_ELF`, `LangOptions`.
- Integration role: sets defaults such as PIE enabled, compiler-rt/libc++ preferred, strong stack protector, DWARF v2, outline atomics on AArch64, and exposes system include/stdlib/runtime hooks.
- Risks: high-level defaults here materially affect codegen ABI and security posture even before linker logic runs.
- Study notes: compare with `OpenBSD.cpp` to see how these defaults become concrete linker/lib choices.

## `sources/llvm-project/clang/lib/Driver/ToolChains/PPCFreeBSD.cpp`
- Purpose: tiny PowerPC/FreeBSD specialization that prepends wrapper headers.
- Important symbols: `PPCFreeBSDToolChain::AddClangSystemIncludeArgs`.
- Dependencies: `FreeBSD` base, driver resource-dir layout.
- Integration role: inserts `resource/include/ppc_wrappers` before delegating to generic FreeBSD include handling, likely for target-specific header fixes/shims.
- Risks: wrapper ordering matters; if wrappers diverge from upstream headers they can silently alter ABI-visible declarations.
- Study notes: this is a narrow override; understanding behavior requires knowing what lives in `ppc_wrappers`, which is not shown here.

## `sources/llvm-project/clang/lib/Driver/ToolChains/PPCFreeBSD.h`
- Purpose: declares the minimal PowerPC/FreeBSD override class.
- Important symbols: `PPCFreeBSDToolChain`.
- Dependencies: simple subclass of `FreeBSD`.
- Integration role: only customizes system include setup.
- Risks: none visible beyond dependency on wrapper include correctness.
- Study notes: header confirms this target is almost entirely inherited behavior.

## `sources/llvm-project/clang/lib/Driver/ToolChains/PPCLinux.cpp`
- Purpose: adds PPC/Linux-specific validation around long-double ABI support and wrapper headers.
- Important symbols: `GlibcSupportsFloat128`, `PPCLinuxToolChain` ctor, `supportIBMLongDouble`, `SupportIEEEFloat128`, `AddClangSystemIncludeArgs`.
- Dependencies: `Linux` base, GCC installation metadata, dynamic linker path resolution, filesystem realpath logic.
- Integration role: warns when requested `-mabi=` long-double mode is unsupported by libc/glibc/C++ stdlib setup; prepends `ppc_wrappers` headers.
- Risks: glibc version parsing is filename-based and assumes `ld-2.xx` / `ld64.so` naming; support checks depend on current linker path and GCC version, so environment/layout changes can change diagnostics.
- Study notes: this file is policy/diagnostic-heavy rather than command-construction-heavy; the main ABI risk is mismatch between chosen long-double mode and shipped libraries.

## `sources/llvm-project/clang/lib/Driver/ToolChains/PPCLinux.h`
- Purpose: declares PowerPC/Linux overrides and private ABI capability probes.
- Important symbols: `PPCLinuxToolChain`, `SupportIEEEFloat128`, `supportIBMLongDouble`.
- Dependencies: `Linux` base.
- Integration role: signals that PPC/Linux customization is focused on include wrappers plus floating-point ABI compatibility checks.
- Risks: private helpers imply policy complexity that callers cannot directly query except through ctor diagnostics.
- Study notes: read with the `.cpp` file; the header is intentionally narrow.

## `sources/llvm-project/clang/lib/Driver/ToolChains/PS4CPU.cpp`
- Purpose: implements PlayStation 4/5 toolchains, including SDK discovery, platform-specific linker invocation, sanitizer/profile runtime selection, and PS-specific visibility/codegen defaults.
- Important symbols: `tools::PScpu::addProfileRTArgs`, `tools::PScpu::Assembler::ConstructJob`, `PS4cpu::Linker::ConstructJob`, `PS5cpu::Linker::ConstructJob`, `PS4PS5Base` ctor, `addClangTargetOptions`, `PS4CPU::addSanitizerArgs`, `PS5CPU::addSanitizerArgs`.
- Dependencies: generic ELF driver helpers, sanitizer/LTO helpers, environment variables `SCE_ORBIS_SDK_DIR` and `SCE_PROSPERO_SDK_DIR`, filesystem/path checks.
- Integration role: discovers SDK roots, sets header/lib roots, constructs `orbis-*` or `prospero-*` tool invocations, injects PS-specific linker scripts, build-id, page sizes, JMC/LTO plugin opts, and platform runtime libraries/stubs.
- Risks: very SDK-layout-sensitive; PS4 and PS5 semantics diverge significantly; linker flag sequences encode platform loader/debugger expectations, so reordering or omission can break produced binaries.
- Study notes: separate PS4 vs PS5 linker paths carefully; PS5 is far more ELF/lld-like, while PS4 leans on target linker defaults and legacy APIs.

## `sources/llvm-project/clang/lib/Driver/ToolChains/PS4CPU.h`
- Purpose: declares shared PS4/PS5 tool abstractions plus platform-specific toolchain classes.
- Important symbols: `tools::PScpu`, `tools::PS4cpu::Linker`, `tools::PS5cpu::Linker`, `toolchains::PS4PS5Base`, `PS4CPU`, `PS5CPU`.
- Dependencies: `Generic_ELF`, `LangOptions`, driver/tool abstractions.
- Integration role: centralizes shared defaults like strong SSP, SCE debugger tuning, PIC default, denormal mode, and abstract hooks for linker name qualification, sanitizer library naming, and profile runtime naming.
- Risks: many platform contracts are virtual and must stay consistent between header and `.cpp`; incorrect SDK-root-derived search paths will affect all downstream behavior.
- Study notes: the header is the best high-level map of what is common between PS4/PS5 and what is target-specific.

## `sources/llvm-project/clang/lib/Driver/ToolChains/SPIRV.cpp`
- Purpose: implements SPIR-V translation/assembly/link steps and a minimal SPIR-V toolchain.
- Important symbols: `constructTranslateCommand`, `constructAssembleCommand`, `constructLLVMLinkCommand`, `SPIRV::Translator::ConstructJob`, `SPIRV::Assembler::ConstructJob`, `SPIRV::Linker::ConstructJob`, `SPIRVToolChain`.
- Dependencies: external tools `llvm-spirv`, `spirv-as`, `spirv-link`, `clang-sycl-linker`, `llvm-lto`; LLVM version macro for versioned binary lookup; generic driver linker helpers.
- Integration role: turns LLVM IR/bitcode/SPIR-V asm into SPIR-V binaries, handles LLVM-bitcode linking separately, and toggles “native LLVM support” when SYCL link or LTO is in play.
- Risks: tool availability is runtime-checked and silently version-fallback-based; `spirv-link` vs `clang-sycl-linker` vs `llvm-lto` dispatch depends on action/type/options and can be surprising.
- Study notes: the file is mostly orchestration around external tools, not codegen logic.

## `sources/llvm-project/clang/lib/Driver/ToolChains/SPIRV.h`
- Purpose: declares SPIR-V helper functions, tool classes, and `SPIRVToolChain`.
- Important symbols: `SPIRV::Translator`, `SPIRV::Assembler`, `SPIRV::Linker`, `SPIRVToolChain`.
- Dependencies: generic `Tool`/`ToolChain`.
- Integration role: sets integrated assembler/backend defaults, disables profiling/PIC/PIE, and exposes custom tool selection for assemble/link actions.
- Risks: `NativeLLVMSupport` is a cached policy bit rather than capability probing of installed tools.
- Study notes: pairs with `.cpp`; header emphasizes that SPIR-V mostly customizes the back-end tool flow, not system headers/libs.

## `sources/llvm-project/clang/lib/Driver/ToolChains/SPIRVOpenMP.cpp`
- Purpose: adds OpenMP offload-specific target options on top of the SPIR-V toolchain.
- Important symbols: `SPIRVOpenMPToolChain::addClangTargetOptions`.
- Dependencies: `addOpenMPDeviceRTL`, host toolchain reference, offload kind discrimination.
- Integration role: when compiling SPIR-V for OpenMP device offload and `offloadlib` is enabled, injects the OpenMP device RTL from the host context.
- Risks: behavior is gated on both offload kind and option defaults; wrong host toolchain or missing RTL will affect device linkability.
- Study notes: very narrow wrapper; all real work is delegated to common OpenMP runtime injection helpers.

## `sources/llvm-project/clang/lib/Driver/ToolChains/SPIRVOpenMP.h`
- Purpose: declares the SPIR-V OpenMP specialization.
- Important symbols: `SPIRVOpenMPToolChain`, `HostTC`.
- Dependencies: inherits from `SPIRVToolChain`.
- Integration role: extends base SPIR-V only for OpenMP device-target option injection.
- Risks: stores a reference to external host toolchain state; lifetime assumptions matter.
- Study notes: header shows the class is intentionally minimal.

## `sources/llvm-project/clang/lib/Driver/ToolChains/SYCL.cpp`
- Purpose: implements SYCL runtime discovery and a SYCL device toolchain that delegates many policies to a host toolchain while filtering unsupported device options.
- Important symbols: `SYCLInstallationDetector`, `addSYCLIncludeArgs`, `getUnsupportedOpts`, `SYCLToolChain` ctor, `TranslateArgs`.
- Dependencies: VFS/path APIs, host `ToolChain`, option table/derived arg list machinery.
- Integration role: finds `LLVMSYCL.lib` or `libLLVMSYCL.so`, adds SYCL headers, warns about unsupported device options, and rewrites forwarded args for device compilation while preserving host target options/includes/stdlib selection.
- Risks: installation detection assumes specific relative install layouts and `DriverDir.starts_with(SysRoot)`; unsupported-option filtering has special-case escape for `-fsanitize=address`, so option propagation is nuanced.
- Study notes: `TranslateArgs` is the critical path: it edits the device arg list rather than building a new policy from scratch.

## `sources/llvm-project/clang/lib/Driver/ToolChains/SYCL.h`
- Purpose: declares the SYCL toolchain wrapper and its delegation points.
- Important symbols: `SYCLToolChain`, `TranslateArgs`, `addSYCLIncludeArgs`, `HostTC`, `SYCLInstallation`.
- Dependencies: `SyclInstallationDetector`, generic toolchain APIs.
- Integration role: exposes an auxiliary host triple, forwards warning/target/include/stdlib policy to the host toolchain, and keeps SYCL-specific include/runtime discovery local.
- Risks: this toolchain is intentionally thin, so correctness depends on host toolchain behavior plus correct arg translation.
- Study notes: useful mental model is “device-facing facade over host policy with a filtered arg set.”

## `sources/llvm-project/clang/lib/Driver/ToolChains/Serenity.cpp`
- Purpose: implements SerenityOS linker behavior and basic include/runtime policy.
- Important symbols: `tools::serenity::Linker::ConstructJob`, `Serenity::getSupportedSanitizers`, ctor, `AddClangSystemIncludeArgs`.
- Dependencies: `Generic_ELF`, common linker helpers, sanitizer/runtime helpers, VFS.
- Integration role: builds an `ld.lld`-style link with Serenity’s loader path, static/static-pie handling, startup objects, compiler-rt selection, optional `-lubsan`, and libc/libc++ linkage.
- Risks: startup-object fallback between compiler-rt `crtbegin/crtend` and file-path `crtbeginS/crtendS` is layout-sensitive; `-z pack-relative-relocs` assumes linker/loader support.
- Study notes: lean file; the main custom behavior is around start/end files and Serenity-specific loader/runtime policy.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Serenity.h`
- Purpose: declares Serenity linker tool and toolchain defaults.
- Important symbols: `tools::serenity::Linker`, `toolchains::Serenity`.
- Dependencies: `Generic_ELF`, `LangOptions`.
- Integration role: sets compiler-rt/libc++ defaults, `ld.lld` default linker, `/usr/lib/Loader.so` dynamic linker, PIE/PIC defaults true, strong SSP, and async unwind tables.
- Risks: default PIE and compiler-rt choices affect all links even though the implementation surface is small.
- Study notes: mostly a default-policy wrapper around the linker implementation in the `.cpp`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Solaris.cpp`
- Purpose: implements Solaris assembler/linker behavior, linker-path selection between Solaris `ld` and GNU `ld`, GCC-install-derived include/lib paths, and Solaris-specific runtime quirks.
- Important symbols: `solaris::isLinkerGnuLd`, `solaris::Linker::getLinkerPath`, `solaris::Linker::ConstructJob`, `getSolarisLibSuffix`, `Solaris` ctor, `addLibStdCxxIncludePaths`.
- Dependencies: `Generic_ELF`, `GCCInstallation`, Solaris/GNU linker differences, language standard parsing, sanitizer/OpenMP/Fortran helpers.
- Integration role: chooses linker implementation and emulation, adds Solaris start files (`values-X*.o`, `crt*`), handles PIE differences between GNU and Solaris ld, injects `libatomic` workaround on 32-bit SPARC, and uses GCC installation info for libstdc++ headers/libs.
- Risks: strong behavioral split between `/usr/bin/ld` and `/usr/gnu/bin/ld`; language-standard-dependent `values-*` object selection is niche and easy to overlook; sanitizer TLS relaxation workaround is Solaris-ld-specific.
- Study notes: this file is one of the richer platform integrations; linker choice is the first branch to understand.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Solaris.h`
- Purpose: declares Solaris assembler/linker tools and the Solaris toolchain interface.
- Important symbols: `tools::solaris::Assembler`, `tools::solaris::Linker`, `toolchains::Solaris`, `isLinkerGnuLd`.
- Dependencies: `Generic_ELF`, GNU assembler base.
- Integration role: exposes Solaris-specific system include/libstdc++ include handling, sanitizer support, default linker selection, and custom assembler/linker builders.
- Risks: mixed GNU/native linker support means callers should not assume one flag vocabulary.
- Study notes: header flags the central architectural choice: GNU-style assembler with selectable GNU or Solaris linker.

## `sources/llvm-project/clang/lib/Driver/ToolChains/TCE.cpp`
- Purpose: defines a very small TCE toolchain that mostly configures program search paths and a few ABI defaults.
- Important symbols: `TCEToolChain` ctor/dtor, `IsMathErrnoDefault`, `isPICDefault`, `isPIEDefault`, `TCELEToolChain`, `TCELE64ToolChain`.
- Dependencies: generic `ToolChain`; no custom tools shown here.
- Integration role: points program lookup at `../libexec` relative to the driver and disables PIC/PIE; comments indicate the toolchain expects llvm bitcode-oriented tooling.
- Risks: sparse implementation means substantial behavior is inherited elsewhere; comments suggest limited feature support and no non-compilation path.
- Study notes: most of the real TCE workflow likely lives outside this file.

## `sources/llvm-project/clang/lib/Driver/ToolChains/TCE.h`
- Purpose: declares the base TCE toolchain and little-endian variants.
- Important symbols: `TCEToolChain`, `TCELEToolChain`, `TCELE64ToolChain`.
- Dependencies: `ToolChain`, `Driver`.
- Integration role: exposes only the basic math/PIC/PIE defaults; no stdlib/runtime customization is visible here.
- Risks: header reflects a skeletal target integration, so missing overrides likely imply generic defaults elsewhere.
- Study notes: treat TCE as a minimal target placeholder in this subset.

## `sources/llvm-project/clang/lib/Driver/ToolChains/UEFI.cpp`
- Purpose: implements a UEFI toolchain centered on `lld-link`-style PE/COFF linking and minimal include handling.
- Important symbols: `UEFI` ctor, `buildLinker`, `AddClangSystemIncludeArgs`, `tools::uefi::Linker::ConstructJob`.
- Dependencies: Windows-style linker flags, sanitizer/XRay/profile runtime helpers, stdlib include path helper.
- Integration role: sets PE output defaults for UEFI apps (`/subsystem:efi_application`, `/entry:EfiMain`, `/tsaware:no`), maps debug and reproducibility flags, optionally adds runtimes, and normalizes `-fuse-ld=lld` to `lld-link`.
- Risks: libc/runtime support is mostly TODO; output assumptions are tailored to TianoCore conventions and may not fit alternative firmware environments.
- Study notes: this is a linker-only target integration; include handling is intentionally minimal.

## `sources/llvm-project/clang/lib/Driver/ToolChains/UEFI.h`
- Purpose: declares the UEFI linker tool and toolchain defaults.
- Important symbols: `tools::uefi::Linker`, `toolchains::UEFI`.
- Dependencies: `ToolChain`.
- Integration role: sets native LLVM support, async unwind tables, PIC forced true, CodeView as default debug format, and exposes system-include and linker-builder overrides.
- Risks: defaults align UEFI with PE/COFF expectations, not generic ELF semantics.
- Study notes: the header makes clear the main specialization is linker/debug-format policy.

## `sources/llvm-project/clang/lib/Driver/ToolChains/VEToolchain.cpp`
- Purpose: implements NEC VE Linux toolchain overrides for paths, headers, libc++, and exception model.
- Important symbols: `VEToolChain` ctor, `AddClangSystemIncludeArgs`, `addClangTargetOptions`, `AddClangCXXStdlibIncludeArgs`, `AddCXXStdlibLibArgs`, `GetExceptionModel`.
- Dependencies: `Linux` base, env vars `NCC_C_INCLUDE_PATH` and `NCC_CPLUS_INCLUDE_PATH`, resource/sysroot path helpers.
- Integration role: rewrites file search paths away from host defaults toward VE-specific sysroot locations, uses `nld` linker, prefers libc++ plus `unwind/pthread/dl`, disables profiling/blocks runtime, and forces `-nostdsysteminc`.
- Risks: heavy dependence on environment variables and `/opt/nec/ve` layout; header search behavior differs materially from generic Linux and can hide host headers only if env/sysroot are correct.
- Study notes: VE is a strong example of “override generic Linux search roots completely.”

## `sources/llvm-project/clang/lib/Driver/ToolChains/VEToolchain.h`
- Purpose: declares the VE-specific Linux-derived toolchain interface.
- Important symbols: `VEToolChain`, overrides for include paths, target options, C++ stdlib libs, exception model, default linker/runtime/stdlib types.
- Dependencies: `Linux`.
- Integration role: fixes libc++ and compiler-rt as defaults and declares `nld` as the linker.
- Risks: because stdlib/runtime are fixed, mismatched external sysroots/toolchains may not integrate cleanly.
- Study notes: header shows VE is opinionated about both runtime and C++ library selection.

## `sources/llvm-project/clang/lib/Driver/ToolChains/WebAssembly.cpp`
- Purpose: implements the WebAssembly toolchain, linker selection, WASI/Emscripten policy, exception-feature coordination, sysroot include/lib layout, and optional post-link `wasm-opt`.
- Important symbols: `WebAssembly::getMultiarchTriple`, `GetCXXExceptionsDir`, `wasm::Linker::getLinkerPath`, `TargetBuildsComponents`, `WantsPthread`, `wasm::Linker::ConstructJob`, `AppendLibDirAndLTODir`, `addClangTargetOptions`, `addLibCxxIncludePaths`, `addLibStdCXXIncludePaths`.
- Dependencies: GNU/common driver helpers, VFS/path APIs, LLVM version string, PIC parsing, sanitizer/runtime helpers, external tools `wasm-ld`, `wasm-component-ld`, `wasm-opt`.
- Integration role: sets multiarch sysroot search, chooses `crt1-command.o` vs `crt1-reactor.o`, handles component-model targets (`wasip2+`), injects pthread/shared-memory semantics, enforces target-feature coupling for threads and Wasm EH, and supports either libc++ or libstdc++.
- Risks: many behaviors depend on target OS/environment naming; Wasm EH/SjLj option validation is complex and spread across normal flags and `-mllvm`; post-link `wasm-opt` mutates the final artifact conditionally.
- Study notes: this is the densest file in the subset; separate concerns into linker-path policy, sysroot layout, feature validation, and stdlib include/lib discovery.

## `sources/llvm-project/clang/lib/Driver/ToolChains/WebAssembly.h`
- Purpose: declares the wasm linker tool and the WebAssembly toolchain overrides.
- Important symbols: `tools::wasm::Linker`, `toolchains::WebAssembly`.
- Dependencies: `ToolChain`, `Gnu.h`.
- Integration role: encodes wasm defaults such as compiler-rt, libc++ default, no PIC/PIE/profiling/blocks runtime, DWARF v4, and custom include/lib discovery hooks.
- Risks: many important methods are private overrides, so this target’s behavior is intentionally sealed behind driver dispatch.
- Study notes: header is a compact inventory of all wasm-specific policy knobs touched by the `.cpp`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/XCore.cpp`
- Purpose: implements XCore assembler/linker invocation through the external `xcc` driver plus environment-variable-based header discovery.
- Important symbols: `tools::XCore::Assembler::ConstructJob`, `tools::XCore::Linker::ConstructJob`, `XCoreToolChain` ctor, `AddClangSystemIncludeArgs`, `addClangTargetOptions`, `AddClangCXXStdlibIncludeArgs`.
- Dependencies: `xcc` external tool, env vars `XCC_C_INCLUDE_PATH` and `XCC_CPLUS_INCLUDE_PATH`, generic driver helpers.
- Integration role: delegates assembly and linking to `xcc`, passes through a small set of options (`-g`, `-fverbose-asm`, `-fexceptions`, `-v`), disables standard system includes, and defaults `-fno-use-cxa-atexit`.
- Risks: almost everything depends on external toolchain/environment setup; no library args are emitted for C++ because `xcc` is expected to own that logic.
- Study notes: this is a delegation-heavy target; Clang acts mostly as frontend plus argument adapter.

## `sources/llvm-project/clang/lib/Driver/ToolChains/XCore.h`
- Purpose: declares XCore assembler/linker tools and the XCore toolchain defaults.
- Important symbols: `tools::XCore::Assembler`, `tools::XCore::Linker`, `XCoreToolChain`.
- Dependencies: `ToolChain`.
- Integration role: disables integrated assembler by default, disables PIC/PIE/profiling/blocks runtime, and exposes header/target-option/C++-stdlib hooks that match the `xcc`-delegation model.
- Risks: empty `AddCXXStdlibLibArgs` is intentional but easy to misread if one expects normal driver-managed C++ linkage.
- Study notes: header reinforces that XCore’s compile pipeline is split: Clang for cc1, `xcc` for assemble/link.
