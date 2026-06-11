## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetMachine.h`
Purpose: declares the AArch64 `TargetMachine` layer that connects LLVM’s generic codegen pipeline to AArch64-specific subtargets, schedulers, object lowering, and machine-function metadata.

Important symbols/configuration:
- `AArch64TargetMachine : CodeGenTargetMachineImpl` is the main entry point.
- `TLOF` stores the target-specific `TargetLoweringObjectFile`.
- `SubtargetMap` caches per-function `AArch64Subtarget` instances; the deleted zero-arg `getSubtargetImpl()` makes the “no default subtarget” rule explicit.
- Pipeline hooks: `createPassConfig`, `registerPassBuilderCallbacks`, `createMachineScheduler`, `createPostMachineScheduler`, `getTargetTransformInfo`.
- MIR/YAML hooks: `createMachineFunctionInfo`, `createDefaultFuncInfoYAML`, `convertFuncInfoToYAML`, `parseMachineFunctionInfo`.
- GlobalISel controls: `getEnableGlobalISelAtO()` and `isGlobalISelOptNone()`.
- Endianness is carried by `isLittle`, with concrete wrappers `AArch64leTargetMachine` and `AArch64beTargetMachine`.

Dependencies:
- Pulls in `AArch64InstrInfo.h`, `AArch64Subtarget.h`, and generic LLVM codegen/data-layout headers.
- Interfaces with `Function`, `MachineFunction`, schedulers, pass manager, YAML MIR parsing, and object file lowering.

Integration role:
- Central coordinator for AArch64 backend behavior across optimization, subtarget selection, instruction scheduling, MIR serialization, and object emission.
- The endian-specific subclasses are the concrete targets exposed to the rest of LLVM target registration.

Risks:
- Per-function subtarget behavior means attribute mismatches or cache-key mistakes would affect correctness broadly.
- `isNoopAddrSpaceCast` only compares pointer sizes; any target-specific semantic difference between address spaces is intentionally ignored here.
- GlobalISel state is subtle because it mixes opt level, CLI enablement, and `optnone` fallback behavior.

Study notes:
- Read this together with the `.cpp` implementation of constructor/reset/subtarget keying to understand how function attributes drive backend behavior.
- The deleted default subtarget accessor is a strong design signal: AArch64 backend decisions are expected to be function-sensitive, not module-global.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetObjectFile.cpp`
Purpose: implements AArch64-specific object-file lowering for ELF and Mach-O, especially relocations, execute-only text handling, DWARF/TLS emission, and pointer-authenticated symbol support.

Important symbols/configuration:
- `EmitAArch64DebugTLSLocation` is a hidden CLI flag controlling DWARF TLS location emission with `DTPREL`.
- `AArch64_ELFTargetObjectFile::Initialize` sets:
  - `PLTPCRelativeSpecifier = AArch64::S_PLT`
  - `SupportIndirectSymViaGOTPCRel = true`
  - `SupportDebugThreadLocalLocation` from the CLI flag
  - `ELF::SHF_AARCH64_PURECODE` on the implicit `.text` section when `FeatureExecuteOnly` is enabled.
- `emitPersonalityValueImpl` emits authenticated personality references when `MachineModuleInfoELF` says signed personalities are enabled, using discriminator `0x7EAD` and `AArch64PACKey::IA`.
- `getIndirectSymViaGOTPCRel` differs by format:
  - ELF uses `MCSpecifierExpr(..., AArch64::S_GOTPCREL)` and permits constant folding into the expression.
  - Mach-O emits `foo@GOT - .` form and asserts no extra offset support.
- `getAuthPtrSlotSymbolHelper` builds/stashes synthetic linker-private `$auth_ptr$...` slot symbols whose payload is an `AArch64AuthMCExpr`.
- `isExecuteOnlyFunction` checks per-function subtarget `genExecuteOnly()` and text section kind.
- ELF section selection overrides rewrite text section kind to `ExecuteOnly`.
- `getDebugThreadLocalSymbol` returns `S_DTPREL`-qualified symbol expressions.

Dependencies:
- Uses AArch64 MC layer pieces (`AArch64MCAsmInfo`, `AArch64TargetStreamer`, `AArch64AuthMCExpr`, relocation specifiers from base info).
- Depends on `MachineModuleInfoELF/MachO`, `MCContext`, `MCExpr`, `MCStreamer`, `Mangler`, `Module`, and DWARF EH encodings.

Integration role:
- Sits below code generation and above assembly/object emission, translating AArch64 ABI/object-format requirements into MC expressions, section flags, and emitted symbols.
- Handles ELF vs Mach-O divergence explicitly rather than via generic TLOF defaults.

Risks:
- Pointer-auth logic is ABI-sensitive: discriminator/key/address-diversity mismatches would break runtime authentication.
- Mach-O path has a hard assert against GOT PC-relative extra offsets; callers must respect that contract.
- Execute-only behavior depends on per-function subtarget state and section kind propagation; misclassification could affect code/data accessibility.
- The debug TLS emission feature is behind a hidden flag, so behavior may differ across invocations in non-obvious ways.

Study notes:
- The helper around auth pointer slot symbols is a good place to trace how pointer-auth metadata becomes concrete linker-visible symbols.
- Compare ELF and Mach-O GOT/TType implementations to see exactly where AArch64 object-format behavior diverges from generic LLVM defaults.
- The `.text` section flag mutation in `Initialize` matters even for the implicitly created empty section, not just explicitly chosen sections.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64TargetObjectFile.h`
Purpose: declares the AArch64 target-lowering object-file classes for ELF, Mach-O, and COFF, exposing the format-specific overrides implemented in the companion `.cpp`.

Important symbols/configuration:
- `AArch64_ELFTargetObjectFile` overrides:
  - `Initialize`
  - `getIndirectSymViaGOTPCRel`
  - `emitPersonalityValueImpl`
  - `getExplicitSectionGlobal`
  - `SelectSectionForGlobal`
  - `getDebugThreadLocalSymbol`
  - plus AArch64-specific `getAuthPtrSlotSymbol`
- `AArch64_MachoTargetObjectFile` overrides:
  - constructor
  - `getTTypeGlobalReference`
  - `getCFIPersonalitySymbol`
  - `getIndirectSymViaGOTPCRel`
  - `getNameWithPrefix`
  - plus `getAuthPtrSlotSymbol`
- `AArch64_COFFTargetObjectFile` is currently just `TargetLoweringObjectFileCOFF` with no extra behavior.

Dependencies:
- Includes `Utils/AArch64BaseInfo.h` for AArch64 relocation/PAC enums and generic LLVM object-lowering headers.

Integration role:
- Provides the format-specific ABI/object emission interface that `AArch64TargetMachine` can instantiate through `TargetLoweringObjectFile`.
- The header makes clear that ELF and Mach-O need custom behavior, while COFF currently reuses the generic implementation.

Risks:
- The public surface exposes several non-generic hooks (`getAuthPtrSlotSymbol`, TLS debug symbol description, Mach-O naming override), indicating format-specific coupling that may need synchronized changes with MC/object-format code.
- The empty COFF subclass is a maintenance signal: if AArch64 COFF gains special relocation or section rules, this file is where divergence likely starts.

Study notes:
- This header is best read as a map of backend object-format specialization points.
- The asymmetry across ELF/Mach-O/COFF is informative: current backend complexity is concentrated in ELF and Darwin paths, especially around EH, GOT access, TLS debug info, and pointer authentication.
