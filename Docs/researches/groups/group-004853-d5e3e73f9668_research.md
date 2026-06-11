## `sources/llvm-project/clang/lib/Basic/Targets/AArch64.cpp`
- Purpose: Implements `AArch64TargetInfo` behavior for Clang front-end target modeling: ABI defaults, macro emission, feature parsing, builtin registration, asm constraints, register naming, and OS-specific AArch64 variants.
- Important symbols/config: builtin shard tables for NEON/FP16/SVE/SME/AArch64; constructor initializes type/align rules, address-space map, FP/half support, `MCountName`, ACLE type exposure, C++ ABI, and atomic/vector limits; `getTargetDefines()` emits the large ACLE/feature macro surface; `handleTargetFeatures()` maps `+feature/-feature` strings into many `Has*` flags and `FPU` mode bits.
- Dependencies/integration: relies heavily on LLVM target parsers (`llvm::AArch64`, `llvm::ARM`) for CPU/arch/branch-protection/FMV parsing; consumes generated builtin tables from `.inc`/`.def` files; integrates with Clang `LangOptions`, `TargetOptions`, diagnostics, inline asm validation, and per-OS subclasses (`WindowsARM64TargetInfo`, `DarwinAArch64TargetInfo`, etc.).
- Risks: feature state is manually normalized in a long imperative parser, so dependency bugs or stale feature interactions are easy to introduce; `getTargetDefinesARMV8x/V9x` chains require maintenance as new architecture revisions appear; macro emission and `hasFeature` lookup must stay consistent with backend/legalizer expectations.
- Study notes: trace flow as `TargetOptions.FeaturesAsWritten` -> `handleTargetFeatures()` -> `computeFeatureLookup()` / `getTargetDefines()`; note special cases for Arm64EC, pointer authentication / BTI / GCS, SVE/SME vscale range inference, and reserved register validation.

## `sources/llvm-project/clang/lib/Basic/Targets/AArch64.h`
- Purpose: Declares the AArch64 target-info class hierarchy and the state used by the implementation file.
- Important symbols/config: `AArch64AddrSpace` plus `ARM64AddrSpaceMap`; `AArch64TargetInfo` stores the full feature bitset (`HasAES`, `HasSME2p2`, `HasPAuthLR`, etc.), `FPU` mode enum, `ArchInfo`, ABI string, and `HasFeatureLookup`; declares macro helpers for Armv8.1-A through Armv9.7-A.
- Dependencies/integration: subclasses cover endian variants and OS/ABI personalities (`WindowsARM64TargetInfo`, `MicrosoftARM64TargetInfo`, `AppleMachOAArch64TargetInfo`, `DarwinAArch64TargetInfo`); hooks directly into `TargetInfo` virtual API for builtins, asm, ABI, calling conventions, target attributes, address spaces, and pointer widths.
- Risks: header exposes a very wide mutable feature surface, so adding a new architectural extension requires synchronized changes in parsing, macro emission, lookup, and possibly subclass behavior; address-space indices must match Clang `LangAS` ordering.
- Study notes: this header is the checklist for any AArch64 feature addition; compare its feature booleans with `computeFeatureLookup()` and `handleTargetFeatures()` in the `.cpp`.

## `sources/llvm-project/clang/lib/Basic/Targets/AMDGPU.cpp`
- Purpose: Implements AMDGPU target-info runtime behavior: address-space mapping policy, builtin exposure, macro generation, CPU validation, feature-map initialization, and host/device aux-target coordination.
- Important symbols/config: two `LangASMap` variants (`AMDGPUDefIsGenMap`, `AMDGPUDefIsPrivMap`) control whether default AS maps to flat or private; constructor derives `GPUKind`, `GPUFeatures`, `WavefrontSize`, `CUMode`, bfloat16 availability, and pointer-size model; `getTargetDefines()` emits GPU family and target-ID macros, including per-feature `__amdgcn_feature_*__`.
- Dependencies/integration: depends on `llvm::AMDGPU` target parser helpers (`fillAMDGPUFeatureMap`, arch-name helpers, target-ID helpers); integrates with offloading/HIP compilation via `setAuxTarget()` and `OffloadArchFeatures`.
- Risks: address-space semantics are central and easy to break, especially the `Mesa3D` / OpenCL generic-AS switch and the dummy SYCL mappings; host/aux-target copying intentionally preserves device-only FP limitations, so later type-system changes must respect that split.
- Study notes: follow `initFeatureMap()` and `handleTargetFeatures()` together; the former asks LLVM to derive legal feature sets, while the latter records a smaller front-end-facing subset for macros and behavior.

## `sources/llvm-project/clang/lib/Basic/Targets/AMDGPU.h`
- Purpose: Declares the final `AMDGPUTargetInfo` class and most of the target-specific semantic hooks for OpenCL/CUDA/HIP/HLSL-like compilation.
- Important symbols/config: stores `GPUKind`, raw `GPUFeatures`, `WavefrontSize`, `CUMode`, `HasImage`, `OffloadArchFeatures`, and canonical `TargetID`; inline helpers define pointer-width behavior by address space, flat-AS superset logic, OpenCL option enablement, null-pointer values, grid values, DWARF AS mapping, and target-ID synthesis.
- Dependencies/integration: ties together Clang `TargetInfo` with LLVM AMDGPU address-space constants and OpenMP grid metadata; many methods are device-language specific (`getOpenCLTypeAddrSpace`, `getCUDABuiltinAddressSpace`, `hasHIPImageSupport`).
- Risks: many semantic decisions are encoded inline in the header, so changes to AMDGPU AS numbering or feature conventions can silently desynchronize front-end and backend; `validateAsmConstraint()` accepts complex register spellings and special registers, which are ABI-sensitive.
- Study notes: this header is unusually policy-heavy; study it before the `.cpp` because many key behaviors are inline and not redefined elsewhere.

## `sources/llvm-project/clang/lib/Basic/Targets/ARC.cpp`
- Purpose: Minimal implementation for ARC target macro emission.
- Important symbols/config: `ARCTargetInfo::getTargetDefines()` only emits `__arc__`.
- Dependencies/integration: relies on the bulk of target semantics being configured in the constructor in the header.
- Risks: almost no dynamic behavior here; any ARC expansion work would likely require adding more macros or target hooks beyond this file.
- Study notes: useful as a contrast case showing how small targets can delegate almost everything to `TargetInfo` defaults plus constructor state.

## `sources/llvm-project/clang/lib/Basic/Targets/ARC.h`
- Purpose: Declares a compact `ARCTargetInfo` with fixed ABI/layout assumptions for the ARC backend.
- Important symbols/config: constructor sets alignment model, pointer/integer typedefs, zero-length bitfield alignment, disables asm variants, and resets data layout; builtins are empty; register list is fixed inline; `BuiltinVaListKind` is `VoidPtrBuiltinVaList`.
- Dependencies/integration: only depends on base `TargetInfo`/`TargetOptions` and triple; almost no parser-driven feature logic.
- Risks: `validateAsmConstraint()` is hardcoded to `false`, so any future inline-asm support requires deliberate front-end work; register naming lives in-header, so ABI changes must touch source, not generated tables.
- Study notes: good file to inspect for the minimum contract a Clang target must satisfy.

## `sources/llvm-project/clang/lib/Basic/Targets/ARM.cpp`
- Purpose: Implements AArch32/Thumb target semantics: ABI selection, architecture parsing, atomics, macro emission, feature parsing, builtin registration, asm constraints, and many OS-specific target subclasses.
- Important symbols/config: `setABIAAPCS()` / `setABIAPCS()` establish layout differences; `setArchInfo()` and `setAtomic()` cache parser-derived architecture state; `handleTargetFeatures()` translates feature strings into `FPU`, `MVE`, crypto, DSP, PAC/BTI, BF16, CDE, division, and alignment flags; `getTargetDefines()` emits the ARM ACLE macro surface and ABI/mode macros.
- Dependencies/integration: depends on `llvm::ARM` target parser for arch/profile/version/CPU/FPU/extensions/branch-protection; generated builtin shards come from NEON, FP16, MVE, CDE, and ARM builtin tables; integrates with Darwin, Windows, MinGW, Cygwin, and target attributes.
- Risks: architecture/ABI interactions are dense, especially ARM vs Thumb mode, soft-float ABI, Neon/VFP distinctions, and M-profile restrictions; feature parsing is hand-maintained and includes compatibility hacks like `+soft-float-abi` and `+arm`/`+thumb` remapping.
- Study notes: the main mental model is arch cache -> ABI choice -> feature map -> macro emission; compare this file with AArch64.cpp to see how Clang keeps ACLE behavior parallel across 32-bit and 64-bit ARM.

## `sources/llvm-project/clang/lib/Basic/Targets/ARM.h`
- Purpose: Declares the ARM target-info family and the cached state needed to model ARM/Thumb front-end semantics.
- Important symbols/config: bitfield-backed enums for `FPUMode`, `MVEMode`, `HWDivMode`; stores ABI/CPU strings, cached parser outputs (`ArchISA`, `ArchKind`, `ArchProfile`, `ArchVersion`, `CPUAttr`, `CPUProfile`), and many feature bits; declares helpers for architecture setup, atomic sizing, Thumb capability, MVE/CDE detection, and macro subsets.
- Dependencies/integration: subclasses cover little/big endian plus Windows, MinGW, Cygwin, Apple Mach-O, and Darwin variants; interfaces with `TargetInfo` for branch protection, feature maps, builtins, asm, EH registers, and ABI properties.
- Risks: many critical properties are compacted into bitfields, making it easy to miss initialization/reset requirements when adding features; header comments show some behavior is compatibility-driven rather than architecture-pure.
- Study notes: use this as the glossary for fields referenced in `ARM.cpp`; especially track `FPU`, `HW_FP`, `LDREX`, and `CPUAttr`, since many macros derive from them.

## `sources/llvm-project/clang/lib/Basic/Targets/AVR.cpp`
- Purpose: Implements AVR target CPU database lookup, architecture capability classification, asm escape expansion, and predefined macro emission.
- Important symbols/config: `MCUInfo` plus the large `AVRMcus[]` table map MCU/family names to predefine names, architecture code, and flash-bank count; helper predicates (`ArchHasELPM`, `ArchHasMOVW`, `ArchHas3BytePC`, etc.) translate architecture code into capabilities; `getTargetDefines()` emits `__AVR_ARCH__`, feature macros, and `__flash*` address-space aliases.
- Dependencies/integration: CPU validation and `-mmcu` behavior are table-driven entirely by visible source; asm escape handling (`%~`, `%!`) encodes backend-relevant differences in jump/call encoding and PC width.
- Risks: the MCU table is large and manually synchronized with GCC/avr-libc; missing or misclassified entries directly affect accepted CPU names and feature macros; architecture helper predicates deliberately approximate some families (`ArchHas3BytePC` comment notes known imprecision).
- Study notes: treat this file as the AVR compatibility database; when adding a chip, the MCU table entry and capability implications are the primary study targets.

## `sources/llvm-project/clang/lib/Basic/Targets/AVR.h`
- Purpose: Declares AVR target layout, register model, asm constraint rules, and CPU-selection state.
- Important symbols/config: constructor hardcodes narrow AVR data model (16-bit pointers/ints, 8-bit alignments, single-precision `double`/`long double`); defines register names and extra aliases for `X/Y/Z` register halves; inline asm constraint validation covers AVR-specific register classes and immediate ranges; integer-type selection prefers `int` for 16-bit widths.
- Dependencies/integration: runtime CPU selection fills `ABI`, `DefineName`, `Arch`, and `NumFlashBanks`, which the `.cpp` consumes for macros; `handleAsmEscapedChar` is target-specific formatting support for inline assembly.
- Risks: data-layout choices are unconventional and central to ABI correctness; the immediate-constraint ranges include a documented frontend/backend mismatch for `I`, so related diagnostics need care.
- Study notes: compare constructor type settings with emitted macros in `.cpp`; AVR is one of the clearest examples of front-end data model divergence from mainstream C targets.

## `sources/llvm-project/clang/lib/Basic/Targets/BPF.cpp`
- Purpose: Implements BPF builtin registration, CPU-name validation, macro emission by ISA version, and a minimal feature handler.
- Important symbols/config: CPU versions `generic/v1/v2/v3/v4/probe`; `getTargetDefines()` maps CPU choice to `__BPF_CPU_VERSION__` and feature macros such as `__BPF_FEATURE_JMP32`, `__BPF_FEATURE_ALU32`, `__BPF_FEATURE_GOTOX`; `handleTargetFeatures()` only tracks `+alu32`.
- Dependencies/integration: builtins come from generated `BuiltinsBPF.inc`; CPU naming and macros are front-end visible ABI/ISA contracts for eBPF code generation.
- Risks: `std::stoi` on `CPU.substr(1)` assumes valid `vN` input after earlier filtering; feature-state is intentionally sparse, so front-end and backend capability checks can diverge if more BPF features appear without corresponding updates.
- Study notes: `probe` is special-cased to version 0 and short-circuits feature macros; the file is mostly a version-to-macro mapping layer.

## `sources/llvm-project/clang/lib/Basic/Targets/BPF.h`
- Purpose: Declares a small BPF target-info with 64-bit pointer/data model, builtin support, and limited feature/asm handling.
- Important symbols/config: constructor sets 64-bit LP64-like typedefs, atomic widths, `RegParmMax = 5`, and disables TLS; `hasFeature()` reports `"bpf"`, `"alu32"`, and `"dwarfris"`; `validateAsmConstraint()` only meaningfully gates `'w'` on `HasAlu32`, though it returns `true` for all inputs.
- Dependencies/integration: integrates with Clang target selection mainly through CPU/version choice and builtins; `allowDebugInfoForExternalRef()` is enabled, which matters for BPF debug metadata.
- Risks: the asm-constraint validator’s unconditional `true` is surprising and may intentionally defer errors later; any future feature growth will need richer state than the single `HasAlu32` boolean.
- Study notes: this is another minimal target, but unlike ARC it still exposes versioned builtins and CPU-driven behavior.

## `sources/llvm-project/clang/lib/Basic/Targets/CSKY.cpp`
- Purpose: Implements CSKY CPU parsing, macro emission, feature parsing, register naming, asm constraints, and minimum global alignment policy.
- Important symbols/config: `setCPU()` uses `llvm::CSKY::parseCPUArch`; `getTargetDefines()` emits generic CSKY macros, ABI version macros, chosen arch/CPU macros, endianness macro, and optional DSP/VDSP/3E3R1 feature macros; `handleTargetFeatures()` toggles boolean feature flags directly from `+feature` strings.
- Dependencies/integration: depends on LLVM CSKY parser for CPU/arch naming; header-stored `ABI`, `Arch`, and booleans drive both macro emission and `hasFeature()`.
- Risks: feature parsing has no normalization or dependency logic, so inconsistent combinations are possible unless rejected elsewhere; comments note big-endian support is not yet implemented, but macros currently hardcode little-endian.
- Study notes: pay attention to the split between `ArchName` and `CPUName`; the code intentionally emits both macro sets when they differ.

## `sources/llvm-project/clang/lib/Basic/Targets/CSKY.h`
- Purpose: Declares CSKY target-info state and default ABI/layout rules.
- Important symbols/config: constructor sets 32-bit style layout, signed `wchar_t`, atomics up to 32 bits, default ABI `abiv2`, and no asm variants; stores ABI, parsed arch, CPU string, and booleans for hard-float/FPU/VDSP/DSP variants.
- Dependencies/integration: virtual hooks cover CPU/ABI selection, builtins (none), asm constraints, feature reporting, and alignment policy; uses `llvm::CSKY` parser enums from the target parser.
- Risks: no builtin tables or richer validation exist here, so front-end support is mostly macro- and constraint-level; ABI handling accepts only `abiv1`/`abiv2`, which is simple but rigid.
- Study notes: use this header to understand which CSKY features are front-end visible at all; if it is not a boolean here, the current target model likely ignores it.

## `sources/llvm-project/clang/lib/Basic/Targets/DirectX.cpp`
- Purpose: Implements DirectX target builtins exposure and a single standard macro family define.
- Important symbols/config: generated DirectX builtin table via `BuiltinsDirectX.inc`; `getTargetDefines()` calls `DefineStd(Builder, "DIRECTX", Opts)`.
- Dependencies/integration: target builtins integrate with HLSL/DirectX front-end behavior; most semantic policy is in the header constructor and `adjust()`.
- Risks: macro surface is intentionally tiny, so any language-mode expectations beyond `DIRECTX` must come from elsewhere.
- Study notes: another thin `.cpp`; most interesting DirectX behavior sits in address spaces and language-option adjustment in the header.

## `sources/llvm-project/clang/lib/Basic/Targets/DirectX.h`
- Purpose: Declares the DirectX/DXIL target-info and its specialized address-space behavior for HLSL-like compilation.
- Important symbols/config: `DirectXAddrSpaceMap` maps OpenCL/HLSL language spaces onto DXIL numeric spaces; constructor disables TLS and VLAs, enables addrspace mangling, half support, no asm variants, element-aligned vectors, sets platform name/version from triple, and selects generic Itanium C++ ABI; `adjust()` disables `Opts.ThreadsafeStatics`.
- Dependencies/integration: integrates directly with language front-end features more than CPU/ISA parsing; builtins come from generated tables in the `.cpp`.
- Risks: address-space numbering is ABI/toolchain relevant and must align with backend expectations; `validateAsmConstraint()` always returns `true`, signaling that inline asm is not meaningfully modeled here.
- Study notes: the explicit `ThreadsafeStatics = false` is a notable front-end semantic override tied to DirectX execution model constraints.

## `sources/llvm-project/clang/lib/Basic/Targets/Hexagon.cpp`
- Purpose: Implements Hexagon macro emission, feature-map initialization, feature handling, register sets, builtin registration, and CPU suffix/revision helpers.
- Important symbols/config: `getTargetDefines()` emits `__hexagon__`, CPU-generation macros, HVX macros (`__HVX__`, `__HVX_ARCH__`, `__HVX_LENGTH__`, deprecated `__HVXDBL__`), audio/tiny-core related macros, physical slot count, and atomic CAS macros; `handleTargetFeatures()` records HVX width/version, long-calls, IEEE FP, audio, and derives half/bfloat16 support from CPU generation.
- Dependencies/integration: generated builtins come from `BuiltinsHexagon.inc` with both normal and `__builtin_HEXAGON_` prefixed info shards; CPU validation is table-like via `Suffixes[]`; feature map prep seeds CPU-derived features before delegating to `TargetInfo`.
- Risks: CPU comparisons such as `CPU.compare("hexagonv68") >= 0` are lexicographic, so correctness depends on controlled naming; HVX macro emission depends on both CPU and feature flags and could drift from backend reality if naming expands.
- Study notes: CPU helpers `getHexagonCPURev()` and `getHexagonCPUSuffix()` are the key utilities for cross-checking generation-specific logic; inspect them before changing any version gate.

## `sources/llvm-project/clang/lib/Basic/Targets/Hexagon.h`
- Purpose: Declares the Hexagon target-info state and inline behavior for asm constraints, features, CPU handling, and cache-line reporting.
- Important symbols/config: stores CPU string, `HVXVersion`, booleans for HVX widths, IEEE FP, audio, and long-calls; constructor sets data-layout-adjacent ABI properties such as large-array alignment, bitfield alignment, 64-bit atomics, bool width, and bf16 format; inline asm validation accepts HVX vector/predicate registers when enabled.
- Dependencies/integration: uses triple and target options only lightly; major integration points are builtins, macro emission, feature map initialization, and EH data register mapping.
- Risks: constructor leaves many semantics to later feature handling, so calling order matters; `hardwareInterferenceSizes()` depends on parsed CPU revision and assumes known versioning.
- Study notes: the header captures the default Hexagon ABI posture; the `.cpp` layers CPU/HVX specialization on top.

## `sources/llvm-project/clang/lib/Basic/Targets/Lanai.cpp`
- Purpose: Implements Lanai register naming/aliasing, CPU validation, feature reporting, and macro emission.
- Important symbols/config: register table names `r0`-`r31`; aliases map ABI roles like `pc`, `sp`, `fp`, `rv`, `rr1`, `rr2`, `rca`; only CPU `v11` is accepted and maps to `CK_V11`; `getTargetDefines()` emits `__lanai__` and `__LANAI_V11__`.
- Dependencies/integration: almost no parser or generated-table dependency; feature model is a single `"lanai"` boolean.
- Risks: `getTargetDefines()` treats `CK_NONE` as unreachable, so any future default/invalid CPU path must ensure `setCPU()` or constructor state prevents it.
- Study notes: this is a very small target; most interesting details are ABI register aliases rather than feature logic.

## `sources/llvm-project/clang/lib/Basic/Targets/Lanai.h`
- Purpose: Declares the Lanai target-info with fixed CPU enum state and minimal target hooks.
- Important symbols/config: constructor resets data layout, sets `RegParmMax = 4`, defaults CPU to `CK_V11`, and forces `MinGlobalAlign = 32` as a temporary compatibility measure; builtins are empty, asm constraints unsupported, va-list is `VoidPtrBuiltinVaList`.
- Dependencies/integration: integrates with Clang mostly through macro emission and register naming; no external parser is used for CPU names.
- Risks: the comment on `MinGlobalAlign` marks it as a workaround, so consumers should not over-interpret it as stable ABI design; unsupported asm constraints mean inline asm coverage is minimal.
- Study notes: the header shows Lanai support is intentionally narrow and firmware-oriented rather than feature-rich.
