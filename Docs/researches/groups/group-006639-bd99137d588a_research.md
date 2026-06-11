## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaRegisterInfo.td`
- Defines Xtensa register metadata for TableGen: base register classes (`XtensaReg`, `ARReg`, `SRReg`, `URReg`, `FPReg`, `BReg`), concrete registers, DWARF numbers for GPR/FPRs, and allocatable register classes such as `AR`, `SR`, `UR`, `FPR`, and `BR`.
- Integration is backend-wide register description input for generated MC/codegen tables; notable details are custom allocation order, alternate names like `SP`=`a1`, grouped MAC16 regs (`MR01/MR23/MR`), and duplicate SR encoding aliases like `INTERRUPT`/`INTSET` at `226`, which is valid only if downstream code distinguishes mnemonic context carefully.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSelectionDAGInfo.cpp`
- Minimal implementation file for Xtensa DAG target info; it pulls in generated SDNode descriptors via `GET_SDNODE_DESC` and constructs `SelectionDAGGenTargetInfo` with `XtensaGenSDNodeInfo`.
- Dependencies are the generated `XtensaGenSDNodeInfo.inc` and the matching header; study note: this file adds no Xtensa-specific behavior beyond wiring generated node metadata into the SelectionDAG layer.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSelectionDAGInfo.h`
- Declares `XtensaSelectionDAGInfo`, a thin subclass of `SelectionDAGGenTargetInfo`, and exposes generated SDNode enums through `GET_SDNODE_ENUM`.
- Its role is the public type boundary for Xtensa DAG metadata; risk is mostly maintenance drift if generated node enums/descriptors evolve but the subtarget continues to instantiate the generic base instead of this Xtensa-specific class.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSubtarget.cpp`
- Implements Xtensa subtarget initialization: chooses default CPU `"generic"`, parses feature strings with generated `ParseSubtargetFeatures`, and constructs core per-subtarget components (`InstrInfo`, lowering, frame lowering).
- Integration point is `TargetSubtargetInfo` for per-function codegen state; the visible risk is that `TSInfo` is initialized as `std::make_unique<SelectionDAGTargetInfo>()` rather than `XtensaSelectionDAGInfo`, so any Xtensa SDNode-specific target info declared elsewhere is currently not used here.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaSubtarget.h`
- Declares the Xtensa subtarget object, stores generated boolean feature flags from `XtensaGenSubtargetInfo.inc`, and provides accessors for frame lowering, instruction info, register info, target lowering, and SelectionDAG info.
- Important symbols are the many `has*()` feature queries (`hasDensity`, `hasMAC16`, `hasWindowed`, `hasSingleFloat`, etc.) and `isWindowedABI()`; this header is the central integration contract consumed by Xtensa codegen components, so feature naming must stay aligned with TableGen-generated fields.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaTargetMachine.cpp`
- Registers the Xtensa target, chooses relocation defaults (`Static` for JIT or unspecified RM), creates per-function subtargets keyed by `target-cpu`/`target-features`, and defines the Xtensa pass pipeline.
- Integration details: `createMachineFunctionInfo` returns `XtensaMachineFunctionInfo`, `addInstSelector()` installs `createXtensaISelDag`, `addIRPasses()` forces atomic expansion, and `addPreEmitPass()` adds branch relaxation; study note: subtarget caching uses concatenated `CPU + FS` as the map key, which is simple but opaque.

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaTargetMachine.h`
- Declares `XtensaTargetMachine` as the backend’s `CodeGenTargetMachineImpl`, owning object-file lowering state and a mutable map of cached `XtensaSubtarget` instances.
- Important API surface is `getSubtargetImpl`, `createPassConfig`, `getObjFileLowering`, and `createMachineFunctionInfo`; integration role is top-level target-machine plumbing between frontend attributes, backend passes, and per-function subtargets.

## `sources/llvm-project/llvm/lib/TargetParser/AArch64TargetParser.cpp`
- Implements AArch64 CPU/arch/extension parsing, FMV priority/support mask construction, alias resolution, valid `-mcpu` list generation, and extension dependency enable/disable logic through `ExtensionSet`.
- Key dependencies are generated definition tables from `AArch64TargetParserDef.inc` plus ARM common canonicalization helpers; risks sit in the special-case dependency rules (`crypto`, `fp16`, SVE AES/SM4/SHA3 shorthands) where subtle architectural-version behavior is encoded procedurally rather than declaratively.

## `sources/llvm-project/llvm/lib/TargetParser/AMDGPUTargetParser.cpp`
- Maps AMDGPU CPU strings to enum kinds, ISA versions, canonical names, and a dense default feature map for many AMDGCN generations, including SPIR-V special handling and wavefront-size validation.
- Integration role is target-feature normalization before backend subtarget construction; the main study point is `fillAMDGCNFeatureMap`’s large switch with intentional fallthrough, where correctness depends on cumulative feature inheritance and on `insertWaveSizeFeature` rejecting contradictory or unsupported wave32/wave64 requests.

## `sources/llvm-project/llvm/lib/TargetParser/ARMTargetParser.cpp`
- Implements ARM architecture, FPU, extension, HWDIV, CPU, and ABI parsing, including default CPU/FPU selection, extension-to-feature expansion, and arch-specific ABI rules.
- Important symbols are `parseArch`, `getFPUFeatures`, `appendArchExtFeatures`, `computeDefaultTargetABI`, and `getARMCPUForArch`; risk areas are the many policy tables embedded in switches and `.def` expansions, especially where extension modifiers also mutate selected FPU state.

## `sources/llvm-project/llvm/lib/TargetParser/ARMTargetParserCommon.cpp`
- Holds ARM/AArch64 shared canonicalization and parsing helpers: arch synonyms, canonical arch-name stripping, ISA/endian parsing, and branch-protection spec parsing.
- It integrates beneath both ARM and AArch64 parsers; study note: `parseBranchProtection` encodes a small ad hoc grammar (`standard`, `none`, `bti`, `pac-ret`, `gcs`) and returns the first bad token via `Err`, which is useful for diagnostics but easy to desynchronize if option syntax changes.

## `sources/llvm-project/llvm/lib/TargetParser/AVRTargetParser.cpp`
- Provides a narrow mapping from AVR ELF `e_flags` architecture constants to feature-set strings like `avr5` or `xmega`.
- Integration role is binary-tooling support for interpreting AVR object metadata; visible risk is incompleteness or ambiguity in the hardcoded `DenseMap`, but the function does return structured errors for unknown flags.

## `sources/llvm-project/llvm/lib/TargetParser/CMakeLists.txt`
- Builds `LLVMTargetParser` from the parser sources in this directory, enables `-Werror=global-constructors` when configured, and links Solaris `kstat` explicitly when needed.
- Integration-wise, this is the component boundary for all target-parser logic; notable configuration dependencies are `Support`, generated `target_parser_gen`, and the fact that `XtensaTargetParser.cpp` is listed even though it is not part of the provided subset.

## `sources/llvm-project/llvm/lib/TargetParser/CSKYTargetParser.cpp`
- Implements CSKY arch/CPU/FPU/extension parsing and feature synthesis, with FPU modes expanded into `+fpuv2_*`, `+fpuv3_*`, and `+fdivdu` feature strings.
- It depends on `.def`-backed name tables and is structurally similar to ARM-style parsers; study note: extension handling is simpler than ARM/AArch64 because there is no visible dependency closure or neg-feature emission beyond straightforward name matching.

## `sources/llvm-project/llvm/lib/TargetParser/Host.cpp`
- Large cross-platform host-detection module for CPU name, CPU feature discovery, process triple normalization, and target-info printing; implementation is mostly split by preprocessor path for x86, ARM/AArch64, PowerPC, S390x, RISC-V, SPARC, LoongArch, Apple, Windows, Linux, AIX, and others.
- Important symbols are `sys::getHostCPUName()`, `sys::getHostCPUFeatures()`, `sys::getProcessTriple()`, and many platform-specific helpers; risks are high because correctness depends on OS APIs, `/proc/cpuinfo` formats, CPUID/hwprobe semantics, and large hand-maintained model tables, but the file is the core runtime bridge for `-mcpu=native` style behavior.

## `sources/llvm-project/llvm/lib/TargetParser/LoongArchTargetParser.cpp`
- Defines canonical LoongArch feature and arch tables from `.def` data, validates arch/feature names, expands architecture names into feature lists, and supplies default arch names for 32/64-bit modes.
- Integration role is front-end/back-end normalization for LoongArch `-march`/`-mcpu`; the special-cased legacy-style names like `la64v1.0` and `la32v1.0` are worth studying because they bypass the main table-driven path.

## `sources/llvm-project/llvm/lib/TargetParser/PPCTargetParser.cpp`
- Implements PPC CPU normalization, valid CPU list generation, default target CPU selection, and derivation of default target-feature maps via generated feature tables.
- Important details are alias normalization (`G5` -> `g5`, `powerpc64le` preserved, `native` delegated to host detection) and the explicit postprocessing for unsupported-but-accepted `8548` plus 32-bit disabling of `quadword-atomics`; this file sits between user-facing CPU names and PPC backend feature bits.

## `sources/llvm-project/llvm/lib/TargetParser/RISCVISAInfo.cpp`
- Core RISC-V ISA-string parser and normalizer: parses `rv32/rv64` strings and profiles, validates extension versions, expands implications/combinations, computes vector length metadata, prints supported/enabled extensions, and derives default ABI.
- Key symbols are `parseArchString`, `parseNormalizedArchString`, `checkDependency`, `updateImplication`, `updateCombination`, `toFeatures`, and `computeDefaultABI`; this is high-risk logic because many ISA rules are encoded as procedural compatibility/implication checks, including experimental extension gating and composite extensions like `g`, `zce`, `zca`, `zcd`, and vector-length constraints.

## `sources/llvm-project/llvm/lib/TargetParser/RISCVTargetParser.cpp`
- Implements RISC-V CPU database lookup, `-mcpu`/`-mtune` parsing, feature extraction from CPU defaults, tune-feature directive parsing, and vector-type encoding/decoding utilities under `RISCVVType`.
- Integration spans both target selection and assembly/MC encoding support; study notes: the tune-feature parser has explicit conflict/implied-feature logic with warning/error separation, and the `RISCVVType` helpers are ABI/binary relevant because they encode the exact bit layout used for `VSETVLI`-style state.

## `sources/llvm-project/llvm/lib/TargetParser/SubtargetFeature.cpp`
- Provides the generic `SubtargetFeatures` utility for collecting `+feature`/`-feature` strings, splitting/joining feature lists, printing them, and seeding a few default Apple PPC features from triples.
- This is shared plumbing used by many targets rather than a parser for one architecture; risk is low, but the Apple-specific defaults are intentionally narrow and visible policy embedded outside target-specific backends.
