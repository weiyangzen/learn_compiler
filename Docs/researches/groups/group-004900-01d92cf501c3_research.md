## `sources/llvm-project/clang/lib/Driver/ToolChain.cpp`
- Purpose: base implementation for Clang driver toolchains. It centralizes argument-derived policy, runtime/library/include path discovery, tool selection, multilib loading, linker resolution, and default behaviors that concrete target toolchains override.
- Important symbols/config:
  - `ToolChain::ToolChain` seeds `CachedRTTIMode`, `CachedExceptionsMode`, runtime/stdlib paths, and arch-specific library paths.
  - Multilib flow is `findMultilibsYAML` -> `loadMultilibsFromYAML` -> `getMultilibFlags`; flags incorporate target triple, arch-specific features (AArch64/ARM/RISCV), RTTI/exceptions, PIC/PIE, and custom `-fmultilib-flag`.
  - Driver-name parsing is handled by `FindDriverSuffix` / `parseDriverSuffix` / `getTargetAndModeFromProgramName`, which infers both driver mode and optional target prefix from `argv[0]`.
  - Runtime naming/path logic is in `getCompilerRTPath`, `buildCompilerRTBasename`, `getCompilerRT`, plus Fortran-specific `addFortranRuntimeLibs` / `addFlangRTLibPath`.
  - Library-family selection is cached by `GetRuntimeLibType`, `GetUnwindLibType`, `GetCXXStdlibType`, `GetCStdlibType`.
- Dependencies: tightly coupled to `Driver`, `ArgList`, `Action`, `Multilib(Set)`, sanitizer/XRay parsers, LLVM triple/path/VFS utilities, and arch helpers in `ToolChains/Arch/*`.
- Integration role: this is the shared contract concrete toolchains such as AIX/AMDGPU/AVR build on. They override linker/assembler builders, include search, target options, default runtime libraries, and specialized path logic.
- Risks:
  - Many behaviors are cached (`runtimeLibType`, `SanitizerArgsChecked`, selected multilibs); incorrect reuse across distinct argument contexts would be subtle.
  - Multilib selection depends on stringified flags and sorted deduplication; small flag-shape changes can silently alter variant matching.
  - `GetLinkerPath` has layered precedence (`--ld-path`, `-fuse-ld`, default linker) and emits diagnostics conditionally; linker flavor/path confusion is easy.
  - Runtime path fallback logic mixes new and legacy layouts; missing files can degrade into confusing error paths rather than hard failure.
- Study notes: follow call chains from `Driver` into `ToolChain::SelectTool`, then inspect one derived toolchain override. Multilib and runtime lookup are the highest-value areas for understanding target-specific driver behavior.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AIX.cpp`
- Purpose: AIX-specific assembler/linker job construction and AIX toolchain policy for headers, libraries, profiling, OpenMP, and target options.
- Important symbols/config:
  - `aix::Assembler::ConstructJob` forces `as` mode with `-a32`/`-a64`, always adds `-many`, forwards `-Wa,` and `-Xassembler`, and only accepts one input.
  - `aix::Linker::ConstructJob` encodes most platform behavior: `-bnso` for static, `-bM:SRE`/`-bnoentry` for shared, address layout via `-bpT`/`-bpD`, startup objects, `-bcdtors:mbr:0:s`, `-blibpath:` from `-rpath`, export list auto-generation with `llvm-nm`, runtime libs, OpenMP libs, profiling paths, and Flang runtime integration.
  - `addTocDataOptions` normalizes the various `-mtocdata`/`-mno-tocdata` forms into a compact final CC1 representation.
  - `AddClangSystemIncludeArgs` and `AddClangCXXStdlibIncludeArgs` enforce AIX header layout, including IBM OpenXL OpenMP/libc++ paths.
  - Defaults are explicit: `GetDefaultCXXStdlibType` returns `libc++`, `GetDefaultRuntimeLibType` returns `compiler-rt`.
- Dependencies: `CommonArgs` helpers such as `AddLinkerInputs`, `addLTOOptions`, `AddRunTimeLibs`; `InstrProf` hook name for profile runtime forcing; AIX linker conventions and Clang `diag::*` diagnostics.
- Integration role: concrete AIX implementation beneath the generic `ToolChain` base. It supplies platform jobs and replaces generic include/library behavior where AIX ABI/tooling differs.
- Risks:
  - Linker command construction is order-sensitive; several comments note that certain flags must precede user-forwarded `-Wl`/`-b` options.
  - Auto-generated export lists for shared libraries depend on `llvm-nm` and temporary file plumbing.
  - Include and library paths are partially hard-coded to IBM OpenXL locations, so packaging/layout mismatches will fail at compile or link time.
  - `-mxcoff-roptr`, build-id validation, and named section enablement are OS-version-sensitive and easy to regress.
- Study notes: read `Linker::ConstructJob` as the authoritative model of AIX linking semantics; it is the densest source of ABI/platform assumptions in this subset.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AIX.h`
- Purpose: declaration surface for the AIX toolchain and its direct assembler/linker tools.
- Important symbols/config:
  - `tools::aix::Assembler` and `tools::aix::Linker` are thin `Tool` subclasses exposing `ConstructJob`.
  - `toolchains::AIX` overrides PIC defaults, native LLVM support, system/C++ include setup, file path lib handling, C++ stdlib linking, target options, profile runtime libs, DWARF version (`3`), debugger tuning (`DBX`), and suppresses arch-specific lib paths.
  - `parseInlineAsmUsingAsmParser()` is runtime-configured via the constructor.
- Dependencies: base `Tool` and `ToolChain` interfaces; no standalone logic beyond the override contract.
- Integration role: defines exactly which extension points AIX customizes relative to generic ELF-ish behavior.
- Risks: header promises a fairly large override surface; behavior drift between declaration intent and `AIX.cpp` implementation would matter because defaults from `ToolChain` are often wrong for AIX.
- Study notes: use this file as an index to AIX-specific hooks before diving into `AIX.cpp`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPU.cpp`
- Purpose: AMDGPU/ROCm toolchain implementation covering ROCm installation discovery, device bitcode library selection, HIP runtime detection, AMDGPU linking, target feature translation, sanitizer support, and OpenCL/HIP/OpenMP device configuration.
- Important symbols/config:
  - `RocmInstallationDetector` is the major subsystem. It discovers ROCm/HIP roots, parses HIP version files, scans device-library directories, tracks common bitcode libs (`ocml`, `ockl`, `opencl`, ABI/version libs, wavefront/unsafe-math/finite-only libs, ASan runtime), and exposes validation helpers.
  - `CommonBitcodeLibsPreferences` derives library choices from code object version, GPU arch attributes, offload kind, math flags, wavefront size, denormal handling, and GPU sanitizer enablement.
  - `amdgpu::Linker::ConstructJob` builds the AMDGPU link step, adds LTO options, target features via `-plugin-opt=-mattr=...`, runtime/sanitizer libs, and optional `crt1.o`.
  - `AMDGPUToolChain::TranslateArgs` rewrites legacy `-march` to `-mcpu`, resolves `-mcpu=native` using `amdgpu-arch`, validates target IDs, and injects OpenCL defaults.
  - `ROCMToolChain::addClangTargetOptions` adds ROCm/OpenCL/common bitcode libraries to CC1, guarded by `-offloadlib`, SPIR-V, LLVM environment, and validated ROCm installation state.
  - Sanitizer gating is target-ID aware: ASan support depends on `xnack+` availability (`isXnackAvailable`).
- Dependencies: Clang target-ID parsing, common driver helpers, LLVM AMDGPU target parser/host detection, VFS/process execution, device code object version utilities, and sanitizer handling.
- Integration role: this is both a concrete target toolchain and a runtime-discovery layer for GPU offloading. It bridges front-end flags into backend features and links ROCm-provided bitcode into device compilation.
- Risks:
  - Discovery logic has many search-path fallbacks (`--rocm-path`, env vars, relative-to-clang, `/opt/rocm*`, `/usr/local`, `/usr`); diagnosing which candidate won is important.
  - Library selection depends on exact file naming conventions and GPU arch canonicalization; missing one file can disable offloading.
  - `-mcpu=native` shells out to `amdgpu-arch`; tool availability and multi-GPU disagreements are explicit failure/warning cases.
  - HIP standard parallelism include setup has multiple independently overrideable paths and late diagnostics.
- Study notes: separate the file mentally into three parts: ROCm/HIP discovery, generic AMDGPU toolchain policy, and ROCM-specific device library injection. The discovery code dominates the complexity.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPU.h`
- Purpose: declarations for the AMDGPU linker tool, generic AMDGPUToolChain, and ROCMToolChain extensions.
- Important symbols/config:
  - `tools::amdgpu::Linker` models `ld.lld` as the default device linker.
  - `AMDGPUToolChain` exposes defaults such as DWARF v5, PIC on, no profiling, native LLVM support, and `ld.lld` as default linker.
  - Public/virtual surface includes `TranslateArgs`, target/include/warning hooks, denormal-mode helpers, `getSystemGPUArchs`, target-ID parsing/checking, and sanitizer support.
  - `ROCMToolChain` adds ROCm device-bitcode integration and a helper to diagnose unsupported options, with different severity for explicit device args.
- Dependencies: `Generic_ELF`, Clang target-ID types, LLVM AMDGPU parser types.
- Integration role: declares the split between generic AMDGPU behavior and ROCm-specific runtime/device-lib behavior, which is then further specialized by OpenMP in another file.
- Risks: several helpers are virtual/protected and intended for reuse by derived toolchains; subtle contract changes here can ripple into HIP/OpenMP/SPIR-V variants.
- Study notes: this header is the quickest map of reusable AMDGPU hooks: argument rewriting, feature derivation, denormal policy, and device-library plumbing.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPUOpenMP.cpp`
- Purpose: OpenMP-offload specialization of ROCMToolChain that reuses host toolchain behavior where possible while injecting AMDGPU device specifics.
- Important symbols/config:
  - Constructor stores `HostTC` and adds the driver directory to program paths for `amdgpu-arch` discovery.
  - `addClangTargetOptions` first delegates to `HostTC`, then appends AMDGPU device bitcode libs for OpenMP offload when `-offloadlib` is enabled.
  - `TranslateArgs` starts from `HostTC.TranslateArgs`, filters unsupported sanitizer coverage, suppresses `-fsanitize=` if GPU sanitization is disabled, forwards remaining args, and forces `-mcpu=<BoundArch>` when present.
  - Warning/include/stdlib/MSVC-version behavior is mostly delegated back to the host toolchain.
  - `getDeviceLibs` returns only common ROCm device libraries when a valid target ID exists.
- Dependencies: `ROCMToolChain`, host `ToolChain`, Clang offload action kinds, option filtering.
- Integration role: adapter layer between host OpenMP compilation semantics and AMDGPU device code generation. It preserves host-side policy for many language/system concerns while attaching ROCm device libraries.
- Risks:
  - Double-delegation can be subtle: host target options are added before AMDGPU device additions, so ordering changes can affect CC1 behavior.
  - Missing or invalid `BoundArch`/target ID means no device libs.
  - Unsupported options are only diagnosed here for selected cases; other host options may still flow through and rely on deeper validation.
- Study notes: compare this file against `ROCMToolChain` to see what OpenMP intentionally inherits from the host versus what is device-only.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AMDGPUOpenMP.h`
- Purpose: declaration of the OpenMP AMDGPU toolchain wrapper around `ROCMToolChain`.
- Important symbols/config:
  - Overrides `getAuxTriple` to expose the host triple.
  - Overrides translation, target/warning/include/stdlib/MSVC-version hooks, plus `getDeviceLibs`.
  - Stores `const ToolChain &HostTC` as the central delegation target.
- Dependencies: `ROCMToolChain`, generic `ToolChain`.
- Integration role: formalizes the “device toolchain backed by host policy” model used in `AMDGPUOpenMP.cpp`.
- Risks: the lifetime of `HostTC` is external; this class assumes it remains valid for the device toolchain’s use.
- Study notes: the header makes the delegation pattern explicit; most overrides exist to bounce host-facing behavior back to `HostTC`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AVR.cpp`
- Purpose: AVR-specific toolchain and linker implementation, including MCU database, avr-libc discovery, include setup, target defaults, compiler-rt naming, and linker command construction.
- Important symbols/config:
  - The huge `MCUInfo` table is core data: MCU name -> subpath, family, and SRAM/data-region origin. Helpers `GetMCUSubPath`, `GetMCUFamilyName`, `GetMCUSectionAddressData` query it.
  - `AVRToolChain` initializes `GCCInstallation`, warns if `-mmcu` is missing, and only configures default search paths when GCC installation is valid and stdlib linking is enabled.
  - `AddClangSystemIncludeArgs` adds `avr-libc/include` when found.
  - `addClangTargetOptions` rejects C/C++ for `avr1`, defaults to `-fno-use-init-array` and `-fno-use-cxa-atexit`.
  - `AVR::Linker::ConstructJob` chooses `avr-ld` unless overridden, adds `--gc-sections`, library paths, device-specific avr-libc/libgcc paths, `__DATA_REGION_ORIGIN__`, LTO options, CRT object, `libgcc` or `compiler-rt`, `-lm -lc -l<cpu>`, optional linker script, `--relax`, and `-m<family>` emulation for `avr-ld`.
  - `getCompilerRT` hardcodes AVR static builtins naming under `<compiler-rt-path>/avr/libclang_rt.<component>.a`.
- Dependencies: `Generic_ELF`, GCC installation detection, common linker helpers, filesystem/path utilities, MCU mapping table maintained in-source.
- Integration role: concrete embedded target toolchain with nonstandard runtime discovery and strong dependence on avr-libc/GCC directory layout.
- Risks:
  - The MCU table is hand-maintained; unknown CPUs degrade into warnings and partial linking behavior.
  - Library/linker script discovery depends on avr-libc and GCC installation layouts.
  - Linking behavior diverges based on `libgcc` vs `compiler-rt`; only static runtime is supported.
  - `avr1` rejection is compile-time only; missing SRAM assumptions are encoded via diagnostics, not type-system constraints.
- Study notes: the MCU table is data, not just metadata; it materially drives link paths, emulation mode, and memory-region symbol definitions.

## `sources/llvm-project/clang/lib/Driver/ToolChains/AVR.h`
- Purpose: declarations for `AVRToolChain` and its linker tool.
- Important symbols/config:
  - `AVRToolChain` overrides system includes, target options, compiler-rt path generation, native LLVM support, and linker construction; it also exposes `findAVRLibcInstallation()` and cached GCC install path access.
  - `tools::AVR::Linker` is a concrete `Tool` named `avr-ld` with `ConstructJob`.
- Dependencies: `Generic_ELF`, `InputInfo`, `Tool`, `ToolChain`.
- Integration role: declares AVR as a specialized ELF target with custom runtime/include/link behavior, but no custom assembler in this subset.
- Risks: `GCCInstallPath` is stored as `StringRef`; correctness depends on the referenced storage lifetime established by the implementation.
- Study notes: use this header to locate the AVR-specific override set before reading the large MCU/linker logic in `AVR.cpp`.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AArch64.cpp`
- Purpose: shared AArch64 driver helpers for CPU/tune selection, feature decoding, triple-derived defaults, and bare-metal detection.
- Important symbols/config:
  - `getAArch64TargetCPUByTriple` and `getAArch64TargetTuneCPUByTriple` encode Apple/Darwin-heavy defaults, with exact OS-version gates for iOS/watchOS/xrOS and Apple Silicon tuning.
  - `getAArch64TargetCPU` and `getAArch64TargetTuneCPU` implement precedence among `-mcpu`, `-march`, `-mtune`, native CPU detection, and triple-derived defaults.
  - Feature decoding uses `llvm::AArch64::ExtensionSet` through `DecodeAArch64Features`, `DecodeAArch64Mcpu`, and `getAArch64ArchFeaturesFromMarch/Mcpu`.
  - `getAArch64TargetFeatures` is the main exported routine: it interprets assembler-vs-compiler-vs-multilib mode, validates feature args, applies modifiers like `-mgeneral-regs-only`, `-mcrc`, `-mtp-mode`, SLS hardening, strict alignment, execute-only, fixed/call-saved registers, erratum workarounds, and BTI-return-twice suppression.
  - `isAArch64BareMetal` recognizes only `{aarch64,aarch64_be}-unknown-unknown-elf`.
- Dependencies: driver diagnostics, LLVM AArch64 target parser/host CPU feature APIs, option parsing.
- Integration role: consumed by higher-level toolchains for feature collection and multilib flag derivation; this is the arch-normalization layer beneath target toolchain policy.
- Risks:
  - Logic is highly order- and precedence-sensitive; `-Wa,-march=`, `-march`, `-mcpu`, triple defaults, and `-mtune` interact.
  - Darwin defaults are date/version-sensitive and explicitly encode policy transitions.
  - Many options append raw backend feature strings; mismatches with backend naming would surface late.
- Study notes: treat `getAArch64TargetFeatures` as the single source of truth for AArch64 driver-to-backend feature mapping in this subset.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AArch64.h`
- Purpose: declaration header for AArch64 arch helper APIs.
- Important symbols/config:
  - Exposes `getAArch64TargetFeatures`, `getAArch64TargetCPU`, `getAArch64TargetTuneCPU`, and `isAArch64BareMetal`.
  - `ForMultilib` parameter on `getAArch64TargetFeatures` is notable because it lets callers avoid compiler-only features during multilib selection.
- Dependencies: `Driver`, `ArgList`, `Triple`, standard containers.
- Integration role: narrow API boundary used by toolchain code such as generic multilib selection and target triple computation.
- Risks: the API combines validation and feature extraction; callers need to understand side effects like diagnostics emission.
- Study notes: this header is small but central because its functions are reused both for backend feature flags and driver multilib decisions.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AMDGPU.cpp`
- Purpose: minimal AMDGPU arch helper implementation for triple adjustment based on `-mcpu`.
- Important symbols/config:
  - `AMDGPU::getAMDGPUArchCPUFromArgs` currently only extracts `-mcpu=`.
  - `AMDGPU::setArchNameInTriple` recognizes a special case: `-mcpu=amdgcnspirv` mutates the triple arch to `spirv64`.
- Dependencies: `Driver`, `ArgList`, `Triple`, option parsing.
- Integration role: used by generic toolchain triple computation (`ToolChain::ComputeLLVMTriple`) to map AMDGPU command-line state into the effective triple.
- Risks:
  - Extremely narrow behavior: only `amdgcnspirv` changes the triple, so other AMDGPU target-ID complexity lives elsewhere.
  - `InputType` is accepted but unused here, which suggests future expansion or interface consistency rather than current behavior.
- Study notes: this file is deliberately small; the substantive AMDGPU logic is in `ToolChains/AMDGPU.cpp`, while this file only handles triple rewriting.

## `sources/llvm-project/clang/lib/Driver/ToolChains/Arch/AMDGPU.h`
- Purpose: declaration header for AMDGPU arch helper functions.
- Important symbols/config:
  - Declares `setArchNameInTriple` and `getAMDGPUArchCPUFromArgs`.
- Dependencies: `ToolChain`, `ArgList`, `Triple`.
- Integration role: thin arch-helper API consumed by generic toolchain code when deriving effective triples from driver args.
- Risks: the API surface is tiny, so behavior is easy to overlook even though triple mutation (`spirv64`) can materially change downstream compilation.
- Study notes: read together with `ToolChain::ComputeLLVMTriple`; that is where these helpers become relevant.
