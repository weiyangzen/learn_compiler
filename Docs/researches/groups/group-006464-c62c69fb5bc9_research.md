## `sources/llvm-project/llvm/lib/Target/AMDGPU/SOPInstructions.td`
Purpose: TableGen source for AMDGPU scalar instruction families `SOP1`, `SOP2`, `SOPK`, `SOPC`, and `SOPP`. It defines pseudo-instruction classes, real encodings, SelectionDAG/GlobalISel-style patterns, subtarget gating, mnemonic aliases/renames, and per-GFX-generation opcode mappings.

Important symbols/configuration:
- Base abstractions: `SOP_Pseudo`, `SOP1_Pseudo`, `SOP2_Pseudo`, `SOPK_Pseudo`, `SOPC_Pseudo`, `SOPP_Pseudo` establish shared flags like `SALU`, scheduling (`SchedRW`), `UseNamedOperandTable`, `has_sdst`, and codegen-only pseudo behavior.
- Real encoding classes: `SOP1_Real`, `SOP2_Real32/64`, `SOPK_Real32/64`, `SOPC_Real`, `SOPP_Real_32/64` map operands into instruction bitfields (`Inst{...}`), so this file is directly ABI/binary-tooling relevant.
- Pattern helpers: `UniformUnaryFrag`, `UniformBinFrag`, `UniformTernaryFrag`, `DivergentBinFrag`, `UniformSelect`, `ScalarNot2Pat` constrain instruction selection to uniform/divergent cases and encode legalization preferences.
- Subtarget predicates are pervasive: `isGFX6...`, `isGFX9Plus`, `isGFX10Plus`, `isGFX11Plus`, `isGFX12Plus`, `isGFX1250Plus`, `HasSALUFloatInsts`, `HasVGPRIndexMode`, `HasSWakeupBarrier`, `HasWaitXcnt`, etc. The same logical opcode often has different availability, opcode numbers, or names by generation.
- Alias/rename machinery is substantial: many `defm` use renamed mnemonics for newer ISAs, e.g. `s_add_co_u32`, `s_min_num_f32`, `s_get_pc_i64`, `s_wait_alu`.

Dependencies:
- Inherits from AMDGPU backend TableGen classes like `InstSI`, `SIMCInstr`, `Enc32/64`, `SPseudoInstSI`, register classes (`SReg_*`, `SSrc_*`), and many target-specific predicates/intrinsics.
- Uses LLVM pattern operators and AMDGPU-specific intrinsics such as `int_amdgcn_*`, `readcyclecounter`, `get_fpmode`.

Integration role:
- Central instruction-description source consumed by TableGen for assembler/disassembler, instruction selection, scheduling metadata, operand naming, and encoding tables.
- Encodes both frontend-visible assembly syntax and backend lowering/selection decisions, so it bridges parser/printer, ISel, and MC layers.

Risks:
- Opcode/mnemonic drift across generations is easy to break because the same logical instruction is repeatedly redefined via `defm` families.
- Pseudos with side effects or custom inserters (`S_GETREG_B32`, barrier pseudos, `S_BARRIER_SIGNAL_ISFIRST_IMM`) carry semantic traps if reused naively in patterns.
- Uniform-vs-divergent pattern gating is correctness-sensitive; relaxing these fragments could select SALU ops for divergent values.
- Some comments note hardware anomalies or current limitations, e.g. `S_GETPC_B64_pseudo` workaround and `FIXME` notes about pattern emission or immediate truncation.

Study notes:
- Read top-down by family: first understand pseudo/real class layering, then one instruction family at a time.
- For ISA evolution, compare `defm` blocks per generation rather than per mnemonic; renames are a recurring theme.
- The pattern sections near the middle are the clearest view of which IR operations intentionally map to scalar ops.
- The bottom half is mostly encoding tables; treat it as the authoritative per-GFX opcode map.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/AMDGPUTargetInfo.cpp`
Purpose: Registers the AMDGPU target triples with LLVM’s `TargetRegistry`.

Important symbols/configuration:
- `getTheR600Target()` and `getTheGCNTarget()` each return a process-wide static `Target`.
- `LLVMInitializeAMDGPUTargetInfo()` registers:
  - `Triple::r600` as `"r600"` / `"AMD GPUs HD2XXX-HD6XXX"`
  - `Triple::amdgcn` as `"amdgcn"` / `"AMD GCN GPUs"`
- Uses `LLVM_ABI` and `LLVM_EXTERNAL_VISIBILITY` so the initializer is exported for LLVM’s target initialization flow.

Dependencies:
- `TargetInfo/AMDGPUTargetInfo.h` for declarations.
- `llvm/MC/TargetRegistry.h` for `RegisterTarget`.
- `llvm/Support/Compiler.h` for visibility/ABI macros.

Integration role:
- Entry point for making AMDGPU target info discoverable to the rest of LLVM, especially CLI tools and libraries that initialize targets dynamically.

Risks:
- Very small file, but correctness depends on stable target names/triples; changing strings affects command-line target selection and downstream tooling expectations.
- `Target` objects are function-local statics, so lifecycle/identity assumptions rely on standard static initialization semantics.

Study notes:
- This is infrastructure glue, not codegen logic.
- Useful as the minimal map from LLVM triples to AMDGPU backend target objects.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/AMDGPUTargetInfo.h`
Purpose: Public declaration header for AMDGPU target-info entry points.

Important symbols/configuration:
- Forward declares `class Target`.
- Declares `getTheR600Target()` and `getTheGCNTarget()` in namespace `llvm`.

Dependencies:
- No heavy includes; intentionally lightweight for target-info consumers.

Integration role:
- Shared interface used by the `.cpp` target-registration unit and any callers needing access to AMDGPU `Target` singletons.

Risks:
- Minimal surface area; main risk is declaration/definition mismatch if target names or signatures change elsewhere.

Study notes:
- This file only exposes the two target handles; all registration behavior lives in the `.cpp`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/TargetInfo/CMakeLists.txt`
Purpose: Build definition for the AMDGPU target-info component library.

Important symbols/configuration:
- Creates `LLVMAMDGPUInfo` from `AMDGPUTargetInfo.cpp`.
- Links against LLVM `MC` and `Support`.
- Adds the library to the `AMDGPU` component.

Dependencies:
- CMake/LLVM build system macros, especially `add_llvm_component_library`.

Integration role:
- Separates lightweight target-info registration into its own component, consistent with LLVM’s modular target build layout.

Risks:
- If source or link dependencies drift, target initialization can fail at build or link time even though backend code exists.
- The component boundary matters for consumers that link only target-info vs full backend.

Study notes:
- Confirms `TargetInfo` is intentionally tiny and independently linkable.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUAsmUtils.cpp`
Purpose: Shared assembler/parser/inst-printer utility implementation for AMDGPU symbolic operands and format tables.

Important symbols/configuration:
- Generic lookup helpers:
  - `getNameFromOperandTable(...)` does binary search by encoding and respects per-entry subtarget predicates.
  - `getEncodingFromOperandTable(...)` scans by name and distinguishes unknown vs unsupported with `OPR_ID_*`.
- `DepCtr::DepCtrInfo`: bitfield metadata for dependency-counter operands, including width/shift/defaults and optional GFX constraints.
- `SendMsg`: tables and helpers for symbolic `sendmsg` IDs and message ops. Availability is GFX-dependent and includes both request and return-style messages.
- `WaitEvent`: symbolic encoding for `s_wait_event` masks, notably differing between GFX11 and GFX12+ syntax.
- `Hwreg`: very large name-to-hardware-register-ID table with many aliases and generation-specific entries; ordering matters because lookups prefer first valid entry at a shared encoding.
- `MTBUFFormat`: symbolic arrays and `Dfmt/Nfmt -> UFmt` translation tables for buffer formats on different architectures (`GFX10`, `GFX11`, plus older `Nfmt` naming variants).
- `Swizzle::IdSymbolic`, `VGPRIndexMode::IdSymbolic`, `UCVersion::getGFXVersions()` provide symbolic naming for other operand syntaxes and `s_version` codes.

Dependencies:
- `AMDGPUAsmUtils.h` for declarations and operand structs.
- `AMDGPUBaseInfo.h` and `SIDefines.h` for IDs, enum values, predicate helpers like `isGFX11Plus`, and format constants.
- Implicitly relies on `MCSubtargetInfo` predicate evaluation to choose legal names/encodings.

Integration role:
- Shared backend utility layer for textual AMDGPU assembly syntax and disassembly naming.
- Couples directly to instruction definitions in `SOPInstructions.td` where operands like `SendMsg`, `WaitEvent`, `hwreg`, `DepCtr`, and `GPRIdxMode` appear.

Risks:
- Table ordering is correctness-critical: comments explicitly require ascending encoding for binary search and primary-name-first ordering for aliases.
- Duplicate encodings across generations/aliases are common; wrong predicate ordering will silently change printed names.
- `Hwreg` is especially fragile because multiple names intentionally map to the same encoding with different subtarget conditions.
- Format translation arrays are effectively ABI-facing for assembler/disassembler behavior; enum/table drift against `SIDefines.h` would corrupt textual encoding round-trips.

Study notes:
- Best studied as “data tables plus two generic lookup primitives.”
- Cross-check comments about sync requirements: `Swizzle::IdSymbolic`, `VGPRIndexMode::IdSymbolic`, and many register/format tables must stay aligned with enums/constants elsewhere.
- `UCVersion::getGFXVersions()` is a compact summary of which GFX generations expose `s_version`.

## `sources/llvm-project/llvm/lib/Target/AMDGPU/Utils/AMDGPUAsmUtils.h`
Purpose: Declaration header for AMDGPU assembler utility tables, lookup APIs, and operand metadata structures.

Important symbols/configuration:
- Error/sentinel constants: `OPR_ID_UNKNOWN`, `OPR_ID_UNSUPPORTED`, `OPR_ID_DUPLICATE`, `OPR_VAL_INVALID`.
- `CustomOperand`: symbolic operand name, encoding, and optional subtarget predicate.
- `CustomOperandVal`: bitfield-style operand descriptor with decode/encode helpers, mask derivation, value validation, and subtarget support check. `Mask` defaults to `(1 << Width) - 1`.
- Namespace APIs mirror the `.cpp` tables:
  - `SendMsg`, `WaitEvent`, `Hwreg`
  - `MTBUFFormat` exported symbolic arrays and translation tables
  - `Swizzle`, `VGPRIndexMode`
  - `UCVersion::GFXVersion` and `getGFXVersions()`
  - `WMMAMods` constexpr symbolic-name arrays

Dependencies:
- Includes `SIDefines.h` and `llvm/ADT/StringRef.h`.
- Forward declares `StringLiteral` and `MCSubtargetInfo`.

Integration role:
- Public interface for asm parser / inst printer / other AMDGPU backend code needing symbolic operand conversions or table-driven operand encoding support.

Risks:
- `CustomOperandVal::Mask` depends on `Width`; extreme widths would make `1 << Width` hazardous, though visible table usage stays small.
- Header-level sync requirements with `SIDefines.h` enums are manual and easy to violate, especially for `WMMAMods`, `Swizzle`, and `VGPRIndexMode`.
- Because the API exposes raw arrays and sentinel integers, callers must handle unsupported/unknown cases carefully.

Study notes:
- This header defines the compact vocabulary needed to understand the `.cpp` tables.
- `CustomOperandVal` is the key reusable abstraction for packed immediate subfields.
