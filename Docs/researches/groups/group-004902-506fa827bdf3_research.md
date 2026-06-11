## `sources/llvm-project/clang/lib/Driver/ToolChains/Clang.h`
- Declares the main Clang driver-side tool interfaces used to turn `Compilation`/`JobAction` state into concrete compiler, assembler, offload, and linker-wrapper jobs.
- `tools::Clang` is the central compiler tool abstraction. Key responsibilities exposed here are preprocessing option assembly, target option rendering, per-architecture target arg injection (`AddAArch64TargetArgs`, `AddRISCVTargetArgs`, `AddX86TargetArgs`, etc.), Objective-C runtime handling, CL-mode arg translation, and final `ConstructJob`.
- `HasBackend` distinguishes whether this tool instance can invoke the integrated LLVM backend; the class also advertises integrated CPP/assembler/backend/IR emission capabilities via overrides.
- The header shows driver support for compilation database emission through mutable `CompilationDatabase` state plus `DumpCompilationDatabase*` helpers, implying `ConstructJob` can side-effect JSON-like build metadata while still being logically `const`.
- Other declared tools are integration points for offloading and binary packaging: `ClangAs`, `OffloadBundler`, `OffloadPackager`, and `LinkerWrapper`. They all fit the same `Tool` interface and are selected by toolchains/actions elsewhere.
- `getCXX20NamedModuleOutputPath` is a notable build-output policy helper. Its comment documents precedence between `-fmodule-output=`, explicit `-o -c`, and inferred input-based naming.
- Dependencies are driver-core types (`Tool`, `Compilation`, `JobAction`, `InputInfo`), LLVM option parsing, target triples, and `ObjCRuntime`.
- Risk/study note: this file is interface-only. Behavior is spread across corresponding `.cpp` implementations, so understanding real flag ordering and output naming requires following `ConstructJob` and the target-specific helpers there.

## `sources/llvm-project/clang/lib/Driver/ToolChains/CommonArgs.cpp`
- This is a large shared policy layer for Clang driver toolchains. It centralizes argument-to-backend/linker translation for frame pointers, CPU/feature selection, linker inputs, LTO, PIC/PIE, debug info, sanitizer/XRay runtimes, OpenMP/offload device libraries, code model, vectorization, and assorted diagnostics.
- CPU/feature selection is split into reusable helpers: `getCPUName`, `handleTargetFeaturesGroup`, `unifyTargetFeatures`, and `getTargetFeatures`. These dispatch into arch-specific submodules (`Arch/AArch64.h`, `Arch/ARM.h`, `Arch/RISCV.h`, etc.) and normalize final `-target-feature` emissions.
- Frame-pointer policy is unusually detailed. `getFramePointerKind` derives `CodeGenOptions::FramePointerKind` from target defaults plus flags like `-f(no-)omit-frame-pointer`, `-mframe-chain=`, `-m(no-)reserve-frame-pointer-reg`, and leaf-frame-pointer options. The comments encode the valid state matrix.
- Link-time handling is a major integration role. `AddLinkerInputs`, `getLDMOption`, `addLinkerCompressDebugSectionsOption`, `addDTLTOOptions`, and especially `addLTOOptions` translate driver flags into gold/LLD/AIX-plugin arguments, including CPU, opt level, split DWARF, ThinLTO, matrix lowering, profile data, TLS, remark files, machine outliner, and assembler-derived options.
- Runtime library injection is another core cluster: `addOpenMPRuntime`, `addSanitizerRuntimes`, `linkSanitizerRuntimeDeps`, `addXRayRuntime`, `AddRunTimeLibs`, `AddLibgcc`, and `AddUnwindLibrary`. These functions are sensitive to target OS, shared/static mode, runtime library choice, and command ordering.
- PIC/debug/codegen policy is consolidated in `ParsePICArgs`, `getStaticPIE`, `ParseFunctionAlignment`, `addDebugInfoKind`, `getDwarfVersion`, `getDebugFissionKind`, `AddAssemblerKPIC`, `addMCModel`, `renderGlobalISelOptions`, and vectorization helpers. This file effectively defines the driver’s canonical interpretation of many user-visible flags.
- Offload/device-library support is substantial: `AddStaticDeviceLibs`, `SDLSearch`, `GetSDLFromOffloadArchive`, `addOpenMPDeviceRTL`, `addOpenCLBuiltinsLib`, and offload compression helpers show how GPU/device bitcode or archives are discovered via `LIBRARY_PATH`, `-L`, bundled archives, and resource/toolchain paths.
- Dependencies are broad: Clang driver/frontend/config headers, LLVM filesystem/process/path/program/threading/YAML support, many target parsers, and per-arch helper namespaces. This file is shared infrastructure rather than a single toolchain.
- Risks: behavior is highly order-sensitive and target-specific; many helpers depend on environment variables, filesystem existence, tool availability, and subtle option precedence. Regressions here can fan out across all nontrivial driver invocations.
- Study note: the highest-value reading path is `getCPUName`/`getTargetFeatures`, `ParsePICArgs`, `addLTOOptions`, `addSanitizerRuntimes`, and `AddStaticDeviceLibs`, since they expose most of the driver’s cross-platform policy surface.

## `sources/llvm-project/clang/lib/Driver/ToolChains/CrossWindows.cpp`
- Implements a GNU-style cross-Windows toolchain: external assembler job construction, linker job construction, and `CrossWindowsToolChain` defaults for PIC, includes, stdlib, and sanitizer support.
- `tools::CrossWindows::Assembler::ConstructJob` is minimal: it picks `--32`/`--64` for x86/x86_64, forwards `-Wa,` and `-Xassembler`, writes `-o`, and invokes `as` from the toolchain path. ARM/AArch64 do not need extra mode flags here.
- `tools::CrossWindows::Linker::ConstructJob` maps the target arch onto GNU ld emulations (`thumb2pe`, `arm64pe`, `i386pe`, `i386pep`), chooses Windows CRT entrypoints, supports `-shared`, `-pie`, `-rdynamic`, `-s`, import library generation, and then composes library inputs via `AddLinkerInputs`, C++ stdlib hooks, runtime libs, and ASan thunks.
- Runtime behavior is explicit: default C runtime is `-lmsvcrt`; `AddRunTimeLibs` is reused for compiler runtime/unwind decisions; ASan on Windows gets special thunk libraries plus an undefined-symbol keepalive for SEH interception.
- Toolchain policy defaults are conservative: unwind tables are only asynchronous on `x86_64`, PIC/PIE/default-forced PIC are only true on `x86_64`, stack protector default is off, and libc++ is the only C++ stdlib library explicitly supported in this file.
- Include path setup uses `SysRoot` directly: `/usr/local/include`, Clang resource includes, `/usr/include`, and libc++ headers at `/usr/include/c++/v1`, with `-nostdinc`/`-nostdincxx` respected.
- Supported sanitizers extend the base toolchain mask with address, pointer-compare, and pointer-subtract.
- Risks: entrypoint naming and linker emulation are arch-specific and partially marked FIXME; the code assumes GNU binutils-style Windows cross tools and does not model MSVC CRT flavor selection (`/MT`/`/MD` TODOs).

## `sources/llvm-project/clang/lib/Driver/ToolChains/CrossWindows.h`
- Declares the cross-Windows toolchain surface: `tools::CrossWindows::Assembler`, `tools::CrossWindows::Linker`, and `toolchains::CrossWindowsToolChain`.
- `Assembler` and `Linker` are thin `Tool` subclasses exposing `ConstructJob`; `Linker` also marks itself as a link job and both disable integrated CPP.
- `CrossWindowsToolChain` inherits `Generic_GCC`, signaling that this environment reuses GCC-style search path and linker conventions rather than MSVC-native ones.
- Important declared policy hooks are unwind-table defaults, PIC/PIE defaults, system/C++ include injection, C++ stdlib library injection, supported sanitizers, and tool construction.
- `GetDefaultStackProtectorLevel` is hard-coded to `LangOptions::SSPOff`, which is a significant security-related policy choice exposed directly in the header.
- Integration role: this header is the contract consumed by driver/toolchain selection code; the implementation file fills in the GNU cross-Windows behavior.
- Study note: read this alongside `CrossWindows.cpp` to map each override to the concrete command-line behavior.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Cuda.cpp`
- Implements both CUDA installation detection and NVIDIA device toolchains/jobs. It covers host-side CUDA discovery, NVPTX assembly/link/fatbinary construction, debug-info policy, GPU architecture detection, and CUDA/OpenMP device runtime injection.
- `CudaInstallationDetector` is a filesystem-driven probe. It searches candidate install roots from explicit `--cuda-path`, Windows default install locations, `ptxas` discovery, `/usr/local/cuda*`, and Debian-specific `/usr/lib/cuda`. Validation checks `bin`, `include`, and optionally `nvvm/libdevice`.
- CUDA version detection is text-based: `parseCudaHFile` scans `cuda.h` for `#define CUDA_VERSION`, `getCudaVersion` maps raw integers to `CudaVersion` enum buckets, and fallback heuristics distinguish old CUDA 7-era layouts from newer libdevice layouts.
- `LibDeviceMap` construction is version-sensitive. CUDA 9+ uses a single `libdevice.10.bc`; older versions map `compute_*` filenames onto multiple `sm_*` targets to mimic NVCC behavior.
- Device debug behavior is centralized in `mustEmitDebugInfo`: it decides between no device debug, line directives only, or host-equivalent debug info based on `-g*`, optimization, and `--cuda-noopt-device-debug`.
- `NVPTX::Assembler::ConstructJob` invokes `ptxas`, derives the GPU arch from the offload action or `-march`, maps host `-O` flags into `ptxas` levels, handles device debug restrictions, forwards `-Xcuda-ptxas`, and chooses relocatable mode based on CUDA/OpenMP offloading mode.
- `NVPTX::FatBinary::ConstructJob` stitches PTX/ELF device outputs into a fatbinary, with conditional PTX inclusion controlled by `--cuda-include-ptx` / `--no-cuda-include-ptx`.
- `NVPTX::Linker::ConstructJob` uses `clang-nvlink-wrapper`, not raw `nvlink`, and layers in library search paths, linker inputs, LTO options, PTX target features, profile/sanitizer runtime libs, and optional stdlib/startfiles.
- `NVPTXToolChain` is the standalone device toolchain. It is cross-compiling, non-PIC, non-profiling, always external-assembler-based, DWARF2-only, and able to discover system GPU archs via `nvptx-arch` when `-march=native` is used.
- `CudaToolChain` wraps `NVPTXToolChain` but delegates many policies to the host toolchain (`HostTC`): warning options, stdlib type, includes, MSVC version. It adds CUDA-specific CC1 flags, libdevice bitcode, optional OpenMP device RTL, CUDA include wrappers, and device denormal-mode policy.
- Risks: install discovery is heuristic and environment-dependent; version-to-PTX mapping must track CUDA releases; libdevice naming rules and debug-mode behavior are easy regression points; many flows depend on offload mode and whether LTO/new offload driver are enabled.
- Study note: the most important control paths are `CudaInstallationDetector` construction, `mustEmitDebugInfo`, `NVPTX::Assembler::ConstructJob`, `NVPTXToolChain::TranslateArgs`, and `CudaToolChain::addClangTargetOptions`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Cuda.h`
- Declares the NVIDIA device toolchain layer: `tools::NVPTX::Assembler`, `FatBinary`, `Linker`, plus `toolchains::NVPTXToolChain` and `CudaToolChain`.
- The tool declarations make the execution model explicit: `ptxas` assembles, `fatbinary` packages CUDA bundles, and `nvlink`-style linking is represented as a distinct tool abstraction.
- `NVPTXToolChain` exposes core device-toolchain policy: no integrated assembler, always cross-compiling, no default PIC/PIE, native LLVM support enabled, profiling disabled, `math_errno` disabled, DWARF version capped at 2, and system GPU arch detection via `getSystemGPUArchs`.
- `CudaInstallationDetector CudaInstallation` is stored directly in `NVPTXToolChain`, showing that CUDA binary/libdevice discovery is foundational even for the generic NVPTX path.
- `CudaToolChain` extends `NVPTXToolChain` with a `HostTC` reference and overrides for target options, denormal defaults, include injection, warning propagation, stdlib delegation, sanitizer tolerance, MSVC version delegation, and tool selection.
- `CudaToolChain::HasNativeLLVMSupport()` returning `false` is an important distinction from bare `NVPTXToolChain`; CUDA uses the host/device split and fatbinary packaging path rather than acting like a standalone native LLVM target.
- Integration role: this header defines the offload toolchain contracts that the driver can select for CUDA/NVPTX actions.
- Study note: the header is useful for policy overview; the operational details live almost entirely in `Cuda.cpp`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Cygwin.cpp`
- Implements the Cygwin toolchain as a `Generic_GCC` specialization focused on path setup, exception model selection, and system include discovery.
- The constructor initializes GCC installation data, computes a sysroot, seeds program paths from generic GCC logic, and appends file/library search paths for multiarch libs plus common Cygwin locations like `/lib`, `/usr/lib`, and `/usr/lib/w32api`.
- There is a special path heuristic: if Clang’s installed `Dir` is already under the sysroot, `../lib` relative to the driver is also added. This helps local toolchain deployments inside the target root.
- `GetExceptionModel` chooses Windows EH for `x86_64`, `aarch64`, `arm`, and `thumb`, but `DwarfCFI` for other arches, exposing a target-dependent ABI/runtime distinction.
- `AddClangSystemIncludeArgs` honors `-nostdinc`, `-nostdlibinc`, and `-nobuiltininc`, then adds `/usr/local/include`, Clang resource includes, multilib includes, `/usr/include/<triple>` when present, `/include`, `/usr/include`, and `/usr/include/w32api`.
- If configure-time `C_INCLUDE_DIRS` is set, it short-circuits the default probing logic and uses those directories, prefixing relative ones with the sysroot.
- Dependencies are light: config constants, common arg helpers, path/VFS support, and inherited GCC toolchain behavior.
- Risks: include path order is ABI-sensitive; `C_INCLUDE_DIRS` can completely replace the default search flow; exception model selection is coarse and purely arch-based in this file.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Cygwin.h`
- Declares the `toolchains::Cygwin` class as a small `Generic_GCC` specialization.
- The public surface is intentionally narrow: constructor, `GetExceptionModel`, and `AddClangSystemIncludeArgs`.
- Integration role: this header signals that most Cygwin behavior is inherited from the generic GCC toolchain, with only a few Cygwin-specific overrides.
- Important configuration point: exception handling and include search are the only explicit customizations visible here, which matches the minimal implementation in `Cygwin.cpp`.
- Study note: this is a straightforward declaration file; nearly all useful behavior is in the implementation or in `Generic_GCC`.
