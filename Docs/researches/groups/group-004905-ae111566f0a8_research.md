## `sources/llvm-project/clang/lib/Driver/ToolChains/HIPUtility.cpp`
- Purpose: shared HIP driver utilities for packaging device code into a fat binary and embedding that fat binary into a host object.
- Important symbols/config:
  - `HIPCodeObjectAlign = 4096` drives bundler alignment and emitted `.p2align`.
  - `normalizeForBundler()` normalizes LLVM triples for `clang-offload-bundler`, using 4-part form unless a target ID is present.
  - `HIPUndefinedFatBinSymbols` scans compilation inputs, object files, archives, and `-l`/`-L` static libraries for `__hip_fatbin*` and `__hip_gpubin_handle*` undefined/defined symbols.
  - `constructHIPFatbinCommand()` builds the `clang-offload-bundler` command, including the hardcoded dummy host entry and `hip` vs `hipv4` offload kind selection.
  - `constructGenerateObjFileFromHIPFatBinary()` emits temporary assembly with `.incbin` plus section/symbol directives, then assembles it with clang.
- Dependencies: driver `Compilation`/`Action` graph, LLVM object/archive readers, `MemoryBuffer`, `MD5Hash`, filesystem helpers, bundler/compression helpers from `CommonArgs`.
- Integration role: this is the bridge between per-arch HIP device outputs and the final host link input; it also synthesizes alias symbols so multiple undefined fatbin references can resolve to one embedded blob.
- Risks:
  - Primary fatbin/handle symbol is chosen from sorted sets, so selection is deterministic but based on lexicographic order rather than explicit ownership.
  - The dummy host target is hardcoded as `host-x86_64-unknown-linux-gnu`; comments call it a temporary workaround.
  - `populateSymbols()` silently skips unreadable non-file linker inputs; real file failures are deferred to the linker.
  - Assembly emission is target-format-sensitive and split across MSVC/Mach-O/ELF branches.
- Study notes: trace the pipeline as `Inputs -> bundler(.hipfb) -> generated asm(.mcin) -> host object`; the symbol collector is the key reason the generated object can satisfy runtime fatbin lookups.

## `sources/llvm-project/clang/lib/Driver/ToolChains/HIPUtility.h`
- Purpose: small declaration header for HIP fatbin/object-generation helpers.
- Important symbols:
  - `getTempFile()`
  - `constructHIPFatbinCommand()`
  - `constructGenerateObjFileFromHIPFatBinary()`
- Dependencies: only `clang/Driver/Tool.h` types are exposed here; implementation details stay in the `.cpp`.
- Integration role: used by HIP-capable toolchains/tools to share the same bundling and embedding path.
- Risks: interface is thin; behavior is almost entirely implicit in the `.cpp`, so callers need to understand output/temp-file side effects from implementation.
- Study notes: this header marks the intended public surface of HIP utility support inside the driver layer.

## `sources/llvm-project/clang/lib/Driver/ToolChains/HLSL.cpp`
- Purpose: implements HLSL-specific tool jobs and argument translation for DXIL, SPIR-V, Metal conversion, root-signature extraction, and validation.
- Important symbols/config:
  - `isLegalShaderModel()`, `tryParseTriple()`, and `tryParseProfile()` convert target profiles like `ps_6_0` into LLVM triples and validate allowed shader-model/environment combinations.
  - `isLegalValidatorVersion()` validates `-dxil-validator-version`.
  - `getSpirvExtOperand()/getSpirvExtArg()` translate `-fspv-extension=` values into `-mllvm -spirv-ext=...`.
  - `Validator`, `MetalConverter`, `LLVMObjcopy` `ConstructJob()` methods wrap `dxv`/`spirv-val`, `metal-shaderconverter`, and `llvm-objcopy`.
  - `HLSLToolChain::TranslateArgs()` is the main compatibility layer from DXC-style options to clang/cc1 options.
  - `ValidationInfo`, `requiresBinaryTranslation()`, `requiresObjcopy()`, and `isLastOutputProducingJob()` control pipeline staging and final-output ownership.
- Dependencies: `CommonArgs`, `Compilation`, `Job`, LLVM `Triple`, `StringSwitch`, `VersionTuple`, and C++ `regex`.
- Integration role: this file is the driver-side policy engine for HLSL, deciding profile legality, tool selection, argument rewriting, and post-compile tool chaining.
- Risks:
  - SPIR-V extension validation uses a permissive regex and then forwards strings into backend parsing.
  - Several tools are enforced with `assert()` (`spirv-val`, `dxv`), so missing binaries are tolerated only in higher-level validation checks, not in raw job construction.
  - `-Fre` is only partially supported and explicitly gated to Metal flows.
  - Output-job determination depends on execution order assumptions across validation/translation/objcopy steps.
- Study notes: the most valuable reading path is `TranslateArgs()` first, then `getValidationInfo()/isLastOutputProducingJob()`, then the per-tool `ConstructJob()` implementations.

## `sources/llvm-project/clang/lib/Driver/ToolChains/HLSL.h`
- Purpose: declares the HLSL tool wrappers and the `HLSLToolChain`.
- Important symbols:
  - Tool wrappers: `tools::hlsl::Validator`, `MetalConverter`, `LLVMObjcopy`.
  - `HLSLToolChain::TranslateArgs()`, `parseTargetProfile()`, `getValidationInfo()`, `requiresBinaryTranslation()`, `requiresObjcopy()`, `isLastOutputProducingJob()`.
  - `ValidationInfo` struct captures whether validation is needed and whether it emits an output artifact.
  - Defaults: no PIC/PIE, DWARF version 4, extra warning options via `addClangWarningOptions()`.
- Dependencies: `Tool`, `ToolChain`, standard LLVM/clang driver types.
- Integration role: defines the toolchain contract for HLSL compilation flows and the lazy tool instances used by action-class dispatch.
- Risks: policy is concentrated in virtual hooks; behavior is non-obvious without the `.cpp`, especially the “last output producing job” rule.
- Study notes: this header is useful to map action classes to external tools and to see which hooks HLSL customizes versus a normal toolchain.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Haiku.cpp`
- Purpose: implements Haiku linker behavior and system include/lib path setup.
- Important symbols/config:
  - `haiku::Linker::ConstructJob()` builds a mostly GNU-style link line but with Haiku-specific start/end files and runtime libs.
  - It claims many irrelevant driver args (`-g`, `-emit-llvm`, `-w`, `-pie`, `-rdynamic`, pthread flags) to suppress warnings.
  - Startup objects: `crti.o`, `crtbeginS.o`, optional `start_dyn.o`, `init_term_dyn.o`, then matching `crtendS.o`, `crtn.o`.
  - Default libs include OpenMP runtime, C++ stdlib, optional Fortran runtime, sanitizer deps, `-lgcc`, `-lgcc_s`, and `-lroot`.
  - `AddClangSystemIncludeArgs()` hardcodes Haiku header layout under `/boot/system/...`.
- Dependencies: `Generic_ELF`, sanitizer helpers, LTO/OpenMP/Fortran runtime helpers, `clang/Config/config.h` for configured include dirs.
- Integration role: this is the Haiku-specific adaptation layer over the generic ELF driver, mainly affecting link choreography and include path discovery.
- Risks:
  - The linker unconditionally pushes `-shared`, which looks surprising and is worth checking against intended Haiku linker semantics.
  - Include path list is long and hardcoded; distro/layout drift would require source changes unless `C_INCLUDE_DIRS` is configured.
  - `-rdynamic` and pthread options are treated as no-ops.
- Study notes: compare this against `Linux.cpp` to see how much of Haiku support is path/runtime customization rather than fundamentally different driver structure.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Haiku.h`
- Purpose: declares the Haiku linker tool and `Haiku` toolchain specialization.
- Important symbols:
  - `tools::haiku::Linker`
  - `toolchains::Haiku`, overriding linker choice, include paths, sanitizer support, debug defaults, PIC defaults, and native LLVM support.
  - Default linker is `ld.lld`.
- Dependencies: `Gnu.h`, `Driver.h`, `ToolChain.h`.
- Integration role: exposes Haiku as a `Generic_ELF` derivative with Haiku-specific defaults.
- Risks: policy is split between defaults here and runtime behavior in `.cpp`; the default linker being `ld.lld` matters for downstream compatibility assumptions.
- Study notes: the header shows Haiku is intentionally close to generic ELF/GNU behavior, with only a small override set.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Hexagon.cpp`
- Purpose: implements Hexagon target-feature derivation, assembler/linker command construction, sysroot/library/include resolution, and C/C++ runtime policy.
- Important symbols/config:
  - `getDefaultHvxLength()`, `handleHVXWarnings()`, `handleHVXTargetFeatures()` manage HVX enablement, length, and version-gated floating-point features.
  - `hexagon::getHexagonTargetFeatures()` combines generic feature-group handling, long-calls, HVX flags, and auto-HVX diagnostics.
  - `hexagon::Assembler::ConstructJob()` invokes `llvm-mc` with `--arch=hexagon`, `-mcpu=hexagon<ver>`, optional `-mhvx-ieee-fp`, and small-data `-gpsize`.
  - `constructHexagonLinkArgs()` is the core linker policy engine, with separate musl and non-musl flows, start/end files, `moslib` handling, runtime libs, and LTO/sanitizer/xray integration.
  - `HexagonToolChain` methods resolve effective sysroot, library/include directories, multilibs, compiler-rt path, runtime/unwind/c++ stdlib defaults, and CPU/HVX version parsing.
- Dependencies: `Linux` base toolchain, multilib support, sanitizer/xray helpers, LLVM filesystem/path/VFS utilities.
- Integration role: Hexagon is a heavily customized Linux-derived target where ABI, sysroot, startup files, and HVX tuning are all driver-controlled.
- Risks:
  - Many behaviors depend on fragile directory conventions (`lib/<cpu>/G0/pic`, `picolibc/<triple>`, musl `usr/lib`).
  - HVX feature legality is validated in the driver; unsupported combinations diagnose early, but missed cases would surface as backend failures.
  - Musl and non-musl link paths diverge significantly, increasing maintenance burden.
- Study notes: read in layers: HVX feature logic, then linker construction, then `HexagonToolChain` path/runtime policy; that mirrors how target selection influences the final link line.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Hexagon.h`
- Purpose: declares Hexagon assembler/linker tools, target-feature helper, and `HexagonToolChain`.
- Important symbols:
  - `tools::hexagon::Assembler`, `tools::hexagon::Linker`, `getHexagonTargetFeatures()`.
  - `HexagonToolChain` overrides include target options, include paths, linker choice, runtime/unwind/C++ stdlib policy, sysroot and library path helpers, optimization-level query, and CPU/HVX helpers.
  - Default linker: `ld.lld` for musl, otherwise `hexagon-link`.
- Dependencies: `Linux.h`, `Tool.h`, `ToolChain.h`, optional/string utilities.
- Integration role: codifies the Hexagon-specific driver API surface and shows how much policy sits above generic Linux behavior.
- Risks: the API surface is broad; callers depend on many Hexagon-only helpers (`GetTargetCPUVersion`, `GetHVXVersion`, `getSmallDataThreshold`) being kept consistent with option parsing.
- Study notes: this header is the map for all Hexagon customization points; the `.cpp` fills in substantial policy behind nearly every declaration.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Hurd.cpp`
- Purpose: implements GNU/Hurd-specific path discovery, dynamic linker selection, include setup, and GCC multiarch adaptation.
- Important symbols/config:
  - `getMultiarchTriple()` maps target arches to Debian/Hurd-style triples like `i386-gnu`, `x86_64-gnu`, `aarch64-gnu`.
  - `getOSLibDir()` selects `lib32`, `lib`, or `lib64` depending on arch.
  - Constructor configures GCC installation, multilib selection, program paths, `ExtraOpts` (`--build-id` when enabled), and extensive library search paths.
  - `getDynamicLinker()` returns per-arch loader paths.
  - `AddClangSystemIncludeArgs()` handles resource includes, configured `C_INCLUDE_DIRS`, multilib includes, multiarch `/usr/include/<triple>`, and fallback `/include` + `/usr/include`.
- Dependencies: `Generic_ELF`/`Generic_GCC`, config macros, VFS/path helpers.
- Integration role: similar to Linux but with Hurd-specific multiarch naming and loader/search-path conventions.
- Risks:
  - Path search ordering is tuned to mimic GCC behavior and is therefore convention-sensitive.
  - Multiarch detection for x86 depends on filesystem existence checks.
  - `ExtraOpts` only gets build-id handling here; linker behavior otherwise comes from generic GNU tools.
- Study notes: compare with `Linux.cpp`; Hurd mostly reuses the Linux/GCC strategy but swaps in different triple spelling and loader rules.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Hurd.h`
- Purpose: declares the `Hurd` toolchain specialization.
- Important symbols:
  - Overrides for system includes, libstdc++ include paths, dynamic linker resolution, extra linker options, assembler/linker builders, and multiarch triple mapping.
  - `ExtraOpts` vector stores linker flags to be appended later.
- Dependencies: `Gnu.h`, `ToolChain.h`.
- Integration role: defines Hurd as a `Generic_ELF` target with GNU-style tools and Hurd-specific path policy.
- Risks: the header exposes mutable `ExtraOpts` as public state on the toolchain object.
- Study notes: useful as a checklist of what Hurd customizes versus inherited GNU/Linux behavior.

## `sources/llvm-project/clang/lib/Driver/ToolChains/InterfaceStubs.cpp`
- Purpose: implements the driver job that merges interface stub inputs via `llvm-ifs`.
- Important symbols/config:
  - `ifstool::Merger::ConstructJob()` builds `llvm-ifs --input-format=IFS --output-format=...`.
  - Output format switches between ELF and IFS based on `-emit-merged-ifs`.
  - Output filename is rewritten to `.ifso` or `.ifs`, with special-case passthrough for `-o -`.
  - Object inputs are rewritten to adjacent `.ifs` paths before being passed to the merger.
- Dependencies: `Compilation`, `CommonArgs`, LLVM path helpers.
- Integration role: post-processes interface-stub artifacts during stub-emission workflows rather than normal linking.
- Risks:
  - Assumes `.ifs` sidecar files exist beside object files.
  - No validation that remapped inputs actually exist before building the command.
- Study notes: this is a thin command-wrapper today; the comment indicates a future direction toward using an in-process IFS library instead of shelling out.

## `sources/llvm-project/clang/lib/Driver/ToolChains/InterfaceStubs.h`
- Purpose: declares the `llvm-ifs` merger tool wrapper.
- Important symbols:
  - `tools::ifstool::Merger`, a non-link job tool with `ConstructJob()`.
- Dependencies: `Tool.h`, `ToolChain.h`.
- Integration role: lets toolchains schedule interface-stub merge actions through the standard driver tool abstraction.
- Risks: minimal abstraction; almost all semantics depend on the external `llvm-ifs` executable.
- Study notes: the header confirms this feature is modeled as a normal driver `Tool`, not a linker specialization.

## `sources/llvm-project/clang/lib/Driver/ToolChains/LFILinux.cpp`
- Purpose: tiny Linux derivative for LFI-specific defaults.
- Important symbols/config:
  - `GetDefaultCXXStdlibType()` forces `libstdc++`.
  - `AddCXXStdlibLibArgs()` delegates to base behavior and then appends `-lc++abi`.
- Dependencies: `LFILinux.h`, `Driver.h`, base `Linux` toolchain behavior.
- Integration role: changes C++ linkage policy without reimplementing broader Linux logic.
- Risks:
  - Mixing `libstdc++` as default with an unconditional extra `-lc++abi` is unusual and can create ABI/library-order coupling.
- Study notes: this file is entirely about link-time stdlib composition; everything else is inherited.

## `sources/llvm-project/clang/lib/Driver/ToolChains/LFILinux.h`
- Purpose: declares the lightweight `LFILinux` specialization.
- Important symbols/config:
  - Constructor pushes linker extras `-z separate-code`.
  - Overrides default C++ stdlib type and stdlib library args.
- Dependencies: `Linux.h`.
- Integration role: models LFI as “Linux plus linker hardening plus custom C++ runtime composition”.
- Risks: the constructor mutates `ExtraOpts` immediately, so all links inherit `-z separate-code`.
- Study notes: almost no independent behavior exists outside the constructor and the two stdlib overrides.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Lanai.h`
- Purpose: declares a minimal Lanai toolchain.
- Important symbols/config:
  - `LanaiToolChain` inherits `Generic_ELF`.
  - `addLibCxxIncludePaths()` and `addLibStdCxxIncludePaths()` are intentionally empty.
- Dependencies: `Gnu.h`, `ToolChain.h`.
- Integration role: signals that Lanai currently relies on generic ELF behavior but has no C++ standard library discovery support.
- Risks: C++ builds will lack automatic standard library include setup unless supplied externally.
- Study notes: there is no `.cpp` here; the absence of logic is itself the main behavior.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Linux.cpp`
- Purpose: the main Linux toolchain implementation for sysroot discovery, multiarch naming, include/lib search paths, linker defaults, sanitizer support, offload runtime linking, and Linux-specific clang target options.
- Important symbols/config:
  - `getMultiarchTriple()` maps LLVM triples to Debian/Android/musl-style library/include triples, with many arch-specific cases.
  - `getOSLibDir()` picks `lib`, `lib32`, `lib64`, `libx32`, or LoongArch/MIPS-specific variants.
  - Constructor configures GCC installation, multilibs, distro-dependent linker extras (`relro`, `now`, page size, RELR packing, hash style, build-id), sysroot-sensitive search paths, and Android/CSKY/MIPS quirks.
  - `computeSysRoot()` handles explicit sysroot, Android relative sysroot, CSKY GCC-derived libc, and MIPS standalone toolchain layouts.
  - `ComputeEffectiveClangTriple()` and `handlePAuthABI()` add AArch64 `pauthtest` ABI handling and default pointer-auth options.
  - `getDynamicLinker()` is a dense arch/libc-specific loader selector covering Android, musl, GNU, MIPS/uClibc, PPC, RISC-V, VE, CSKY, etc.
  - Include/runtime helpers cover builtin/system include ordering, GCC libstdc++ lookup, CUDA/HIP/SYCL includes, offload runtime libs, PIE defaults, sanitizer masks, and profiling runtime hooks.
- Dependencies: architecture helper modules (`ARM`, `LoongArch`, `Mips`, `PPC`, `RISCV`), distro detection, sanitizer args, GCC installation logic, LLVM VFS/path/ProfileData utilities.
- Integration role: this is the central ELF/Linux policy layer that many other toolchains reuse or subclass; it shapes both compile-time defaults and final link behavior.
- Risks:
  - Large matrix of distro/arch/libc/version conditionals; regressions can hide in rarely tested combinations.
  - Search-path ordering is intentionally GCC-compatible and therefore sensitive to filesystem layout assumptions.
  - Pointer-auth defaulting changes ABI-relevant cc1 flags when the effective triple uses `pauthtest`.
  - Offload runtime linking appends concrete shared library paths directly, which couples the driver to installation layout.
- Study notes: split reading into five concerns: constructor path/linker policy, sysroot resolution, dynamic linker selection, include path logic, and runtime/sanitizer/offload hooks.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Linux.h`
- Purpose: declares the Linux toolchain interface and override surface.
- Important symbols:
  - Overrides for multiarch naming, include path setup, CUDA/HIP/SYCL/IAMCU includes, offload runtime libs, runtime/debug/stdlib defaults, PIE/math errno/sanitizer policy, effective triple, sysroot, target options, dynamic linker, extra linker opts, and default linker.
  - `ExtraOpts` stores linker flags accumulated by distro/target policy.
- Dependencies: `Gnu.h`, `ToolChain.h`.
- Integration role: this is the API contract for the primary Linux driver implementation and a base for further specializations such as Hexagon and LFI.
- Risks: many downstream toolchains inherit this broad behavior; subtle base-class changes can affect multiple targets.
- Study notes: the header is a good index of Linux-specific policy knobs before diving into the large `.cpp`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/MSP430.cpp`
- Purpose: implements MSP430 target feature selection, sysroot/include discovery, target predefines, and linker command construction.
- Important symbols/config:
  - `isSupportedMCU()` and `getSupportedHWMult()` derive legal MCU names and hardware multiplier capability from `MSP430Target.def`.
  - `getHWMultLib()` maps `-mhwmult=` policy to the runtime multiplication library (`-lmul_*`).
  - `msp430::getMSP430TargetFeatures()` validates MCU/HWMULT combinations and emits `+hwmult*` or disabling feature flags with warnings/diagnostics on mismatch.
  - `MSP430ToolChain` constructor locates GCC paths and a sysroot-local `msp430-elf/lib/<multilib>`.
  - `addClangTargetOptions()` forces `-nostdsysteminc` and defines MCU-specific preprocessor macros like `__MSP430F...__` / `__MSP430i...__`.
  - `msp430::Linker` builds a bare-metal style link: start files, grouped default libs, simulator vs nosys support, stack protector libs, implicit linker scripts, and end files.
- Dependencies: GNU/common driver helpers, `MSP430Target.def`, GCC installation, path utilities.
- Integration role: this file turns generic ELF support into an MCU-oriented bare-metal flow with device-specific libraries and linker scripts.
- Risks:
  - Implicit linker-script selection depends on `-mmcu` and `D.SysRoot`; missing/incorrect scripts will fail late.
  - `-mhwmult=auto` can silently depend on MCU metadata and emits only warnings on some mismatches.
  - Runtime libraries are added multiple times in some helper paths, likely for ordering reasons.
- Study notes: the hardware-multiplier path is the main target-feature logic; the linker path is the main ABI/runtime policy.

## `sources/llvm-project/clang/lib/Driver/ToolChains/MSP430.h`
- Purpose: declares the MSP430 toolchain and linker tool.
- Important symbols:
  - `MSP430ToolChain` overrides system includes, target options, PIC defaults, unwind behavior, linker construction, and private sysroot computation.
  - `tools::msp430::Linker` with helper methods `AddStartFiles`, `AddDefaultLibs`, `AddEndFiles`.
  - `getMSP430TargetFeatures()` declaration.
- Dependencies: GNU/toolchain/driver headers plus input/tool abstractions.
- Integration role: establishes MSP430 as a no-PIC, no-unwind, custom-linker embedded target inside the driver.
- Risks: no assembler override is declared here, so MSP430 depends on inherited assembler behavior while heavily customizing link behavior.
- Study notes: the header cleanly separates toolchain-level compile defaults from tool-level link assembly.

## `sources/llvm-project/clang/lib/Driver/ToolChains/MSVC.cpp`
- Purpose: implements MSVC toolchain detection, include/library path setup, Windows linker command construction, argument translation from cl-style flags, and Windows-specific runtime/offload behavior.
- Important symbols/config:
  - `FindVisualStudioExecutable()` prefers the detected VS installation over `PATH` to avoid accidentally invoking a foreign `link.exe`.
  - `visualstudio::Linker::ConstructJob()` is the main Windows/COFF linker policy engine: output naming, machine flags, CRT defaults, SYCL handling, MSVC/Windows SDK library paths, sanitizer runtimes, OpenMP libs, linker selection (`link`, `lld-link`, or `-fuse-ld=`), and environment rewriting for cross tools on Windows.
  - `MSVCToolChain` constructor detects VC tools and Windows SDK via command-line overrides, environment, setup config, or registry.
  - `AddClangSystemIncludeArgs()` merges builtin includes, `/imsvc`, `/external:env:`, DIA SDK, `%INCLUDE%`, VC include dirs, UCRT, and Windows SDK include trees.
  - `computeMSVCVersion()` and `ComputeEffectiveClangTriple()` derive an environment-versioned `msvc<ver>` triple.
  - `TranslateArgs()` plus helpers (`TranslateOptArg`, `TranslateDArg`, `TranslatePermissive*`) expand `/O...`, `/Dfoo#bar`, and `/permissive` compatibility flags into clang-style args.
- Dependencies: Windows SDK/MSVC path discovery in LLVM, driver runtime detectors for CUDA/ROCm/SYCL, sanitizer helpers, Windows APIs under `_WIN32`.
- Integration role: this is the main non-GNU driver path for Windows/MSVC environments, covering both tool discovery and command-line compatibility with cl.exe users.
- Risks:
  - Linker behavior depends on many environment variables and filesystem probes; partial VS setups can produce subtle fallback behavior.
  - CRT/SYCL/sanitizer interactions are highly order- and mode-sensitive.
  - Some flows use `assert()` for impossible states or required tools.
  - Cross-arch `PATH` rewriting is Windows-only and complex.
- Study notes: read this in three passes: linker job construction, toolchain discovery/include setup, then cl-compat argument translation.

## `sources/llvm-project/clang/lib/Driver/ToolChains/MSVC.h`
- Purpose: declares the Visual Studio linker tool and the `MSVCToolChain`.
- Important symbols:
  - `tools::visualstudio::Linker`
  - `MSVCToolChain` overrides translation, unwind/PIC/debug defaults, include setup, CUDA/HIP/SYCL hooks, offload runtime libs, Windows SDK/UCRT queries, effective triple/version computation, sanitizer support, verbose info, and target options.
  - Path helpers: `getSubDirectoryPath(...)`, `FoundMSVCInstall()`.
  - Private state tracks Windows SDK overrides, VC toolchain path/layout, and lazy CUDA/ROCm/SYCL detectors.
- Dependencies: compilation/tool headers, Windows driver path utilities, lazy detector wrappers.
- Integration role: defines the full driver-facing surface for MSVC/Windows support.
- Risks: a large amount of mutable discovery state lives on the toolchain object; correctness depends on constructor initialization and external SDK layout helpers.
- Study notes: the header is a concise checklist of all Windows-specific extension points this toolchain owns.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Managarm.cpp`
- Purpose: implements Managarm-specific multiarch naming, path discovery, dynamic linker selection, includes, and sanitizer support on top of generic ELF/GCC behavior.
- Important symbols/config:
  - `getMultiarchTriple()` formats triples like `x86_64-managarm-<env>`.
  - `getOSLibDir()` mirrors Linux-style libdir selection for x86/PPC/SPARC/x32/RISC-V32.
  - Constructor initializes GCC installation, multilibs, program paths, optional `--build-id`, and library search paths under `/lib*` and `/usr/lib*`.
  - `computeSysRoot()` returns explicit sysroot or empty string.
  - `getDynamicLinker()` returns Managarm loaders for AArch64, RISC-V64, and x86_64.
  - `AddClangSystemIncludeArgs()` adds builtin includes, multilib includes, configured `C_INCLUDE_DIRS`, multiarch `/usr/include/<triple>`, and `/include` + `/usr/include`.
- Dependencies: `Generic_ELF`/`Generic_GCC`, RISC-V ABI helper, config macros, sanitizer args, path helpers.
- Integration role: provides a Linux-like ELF target with Managarm-specific triple and loader conventions.
- Risks:
  - Supported arch set is narrow and enforced with `llvm_unreachable`.
  - Include-path handling adds the multiarch include dir unconditionally if the triple string is non-empty, without existence checks.
- Study notes: this is structurally close to Hurd/Linux but intentionally smaller; most of the difference is naming/layout convention.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Managarm.h`
- Purpose: declares the `Managarm` toolchain specialization.
- Important symbols:
  - Overrides for multiarch triple, includes, libstdc++ includes, sanitizer support, sysroot, dynamic linker, extra opts, and assembler/linker builders.
  - Public `ExtraOpts` vector for deferred linker flags.
- Dependencies: `Gnu.h`, `ToolChain.h`.
- Integration role: marks Managarm as a `Generic_ELF` target with custom path/layout policy but standard GNU-style assembler/linker tools.
- Risks: like Hurd, public `ExtraOpts` exposes mutable linker flag state.
- Study notes: the header shows that Managarm support is mostly about filesystem/layout conventions rather than custom job construction.
