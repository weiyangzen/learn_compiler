## `sources/llvm-project/llvm/lib/Target/ARM/AsmParser/CMakeLists.txt`
Purpose: builds the `LLVMARMAsmParser` component from `ARMAsmParser.cpp`, wiring the ARM assembly parser into LLVM’s componentized target build.

Important configuration:
- `add_llvm_component_library(LLVMARMAsmParser ...)` declares a reusable target-scoped library rather than a standalone executable.
- `LINK_COMPONENTS` pulls in ARM target description/info/utils plus generic MC parsing infrastructure: `MC`, `MCParser`, `CodeGenTypes`, `Support`, `TargetParser`.
- `ADD_TO_COMPONENT ARM` makes this library part of the top-level ARM target component.

Dependencies and integration role:
- Depends on ARM metadata layers (`ARMDesc`, `ARMInfo`, `ARMUtils`) and LLVM MC parser infrastructure, so it sits on the textual-assembly ingestion path, parallel to disassembly and codegen pieces.
- This file is minimal but important because wrong link dependencies here would surface as unresolved TableGen-generated matcher/writer/parser symbols at build or registration time.

Risks and study notes:
- Build coupling is implicit: parser implementation likely consumes generated matcher data from the target’s TableGen pipeline configured in the parent `ARM/CMakeLists.txt`.
- Good entry point for understanding ARM textual assembly support, but it contains only wiring, not behavior.

## `sources/llvm-project/llvm/lib/Target/ARM/CMakeLists.txt`
Purpose: defines the ARM target build graph, TableGen outputs, main codegen library, and subdirectories for parser/disassembler/MC metadata.

Important configuration:
- `add_llvm_component_group(ARM HAS_JIT)` declares ARM as a component group with JIT support.
- `set(LLVM_TARGET_DEFINITIONS ARM.td)` makes `ARM.td` the source for all subsequent TableGen runs.
- TableGen emits the core generated artifacts for this target: asm matcher/writer, calling convention, DAG/global isel, disassembler tables, fast isel, MC emitter, pseudo lowering, register bank/info, subtarget info, searchable system register tables.
- `add_public_tablegen_target(ARMCommonTableGen)` exposes generated outputs for reuse by dependent subtargets/components.
- `add_llvm_target(ARMCodeGen ...)` builds the main backend, spanning instruction selection, frame lowering, register info, scheduling/optimization passes, MVE/Thumb support, hardening, and target machine integration.

Dependencies and integration role:
- `LINK_COMPONENTS` shows the backend’s breadth: `CodeGen`, `GlobalISel`, `SelectionDAG`, `AsmPrinter`, `MC`, `TargetParser`, analysis/transforms, and ARM-specific description/info/utils.
- `add_subdirectory(...)` partitions target functionality into `AsmParser`, `Disassembler`, `MCTargetDesc`, `TargetInfo`, and `Utils`, so this file is the structural hub for the ARM backend.

Risks and study notes:
- The TableGen list is ABI/tooling-relevant: generated disassembler tables and register/system-register data are consumed directly by runtime decode paths.
- This file is a strong map of backend scope: classic ARM/Thumb, VFP/NEON, MVE, GlobalISel, security hardening, and microarchitecture-specific passes are all visible here.
- Changes here can silently alter build products or registration ordering even without touching C++ sources.

## `sources/llvm-project/llvm/lib/Target/ARM/Disassembler/ARMDisassembler.cpp`
Purpose: implements ARM/Thumb disassembly from raw bytes to `MCInst`, including register/operand decoding, instruction-family-specific validation, IT/VPT predicate-state tracking, symbolic branch/immediate handling, and target registration.

Important symbols and behavior:
- `ITStatus` and `VPTStatus` maintain Thumb IT-block and MVE VPT-block execution context across successive instructions. They are mutable state inside `ARMDisassembler`.
- `ARMDisassembler` subclasses `MCDisassembler`, owns `MCInstrInfo`, chooses instruction endianness from subtarget features, and dispatches between `getARMInstruction` and `getThumbInstruction`.
- Large families of `Decode*` helpers convert bitfields to MC operands and encode architecture rules:
  - Register class decoders for GPR, SPR/DPR/QPR, paired registers, MVE Q registers, special pseudo-classes.
  - Addressing-mode decoders using `ARM_AM` helpers from `ARMAddressingModes.h`.
  - Specialized decoders for coprocessor ops, loads/stores, VFP/NEON/MVE vector instructions, predication, barriers, system-register transfers, branch targets, Thumb IT/VPT, and low-overhead loop instructions.
- `tryAddingSymbolicOperand` and `tryAddingPcLoadReferenceComment` integrate with `MCDisassembler` symbolic-disassembly callbacks so immediates can become expressions/comments instead of raw integers.
- `checkDecodedInstruction` applies post-decode architectural checks that the generated tables do not enforce cleanly.
- `suggestBytesToSkip` is recovery logic: ARM always skips 4 bytes on failure; Thumb heuristically skips 2 or 4 based on the upcoming halfword.
- `LLVMInitializeARMDisassembler()` registers disassemblers for ARM/Thumb little- and big-endian targets.

Dependencies:
- Consumes ARM target metadata from `ARMBaseInstrInfo.h`, `ARMBaseInfo.h`, `ARMMCTargetDesc.h`, `ARMTargetInfo.h`, and `Utils/ARMBaseInfo.h`.
- Relies heavily on LLVM MC infrastructure: `MCInst`, `MCInstrInfo`, `MCDecoder`, `MCDisassembler`, `TargetRegistry`.
- Includes generated decode tables via `ARMGenDisassemblerTables.inc`; the runtime logic here is layered on top of TableGen-generated primary decode tables.

Integration role:
- This is the runtime decode engine for ARM machine code in LLVM’s MC layer.
- It bridges generated decoder tables and architecture-specific semantic checks, ensuring printed instructions are structurally correct and flagged `SoftFail` when encodings are architecturally unpredictable but still decodable.
- Thumb mode handling is especially stateful: IT/VPT context affects predicates of subsequent instructions, and certain shared ARM/Thumb encodings require post-pass predicate rewrites (`UpdateThumbPredicate`).

Risks:
- The file is high-complexity and stateful. `ITBlock`/`VPTBlock` mutation means decode order matters; failure paths must carefully advance or preserve state to avoid desynchronizing subsequent Thumb instructions.
- Many decoders classify bad encodings as `SoftFail` rather than `Fail`; tooling that ignores this distinction may mis-handle undefined/unpredictable instructions.
- Operand count is validated at runtime against `MCInstrDesc`, and mismatches trigger `reportFatalInternalError`; generated-table changes can therefore convert subtle decode bugs into hard crashes.
- Architecture feature gating is scattered across many helpers. Feature regressions can arise if a decode helper is reused under a new opcode without matching capability checks.
- The implementation mixes ARM, Thumb, VFP, NEON, crypto, coprocessor, and MVE decode paths; local edits can have broad decode-order consequences because `getARMInstruction`/`getThumbInstruction` try multiple decoder tables in sequence.

Study notes:
- Best read top-down as three layers: state/context (`ITStatus`, `VPTStatus`, `ARMDisassembler`), operand decoders (`Decode*Operand` and register classes), then full instruction-family decoders and final dispatch.
- Generated tables do primary opcode recognition; the manual C++ code is mostly operand materialization, validation, ambiguity resolution, and predicate-context repair.
- The Thumb path is the most subtle part: shared encodings, IT/VPT interaction, and decode-table ordering are central to correctness.

## `sources/llvm-project/llvm/lib/Target/ARM/Disassembler/CMakeLists.txt`
Purpose: builds the `LLVMARMDisassembler` component from `ARMDisassembler.cpp`.

Important configuration:
- Uses `add_llvm_component_library(LLVMARMDisassembler ...)`.
- Links ARM target metadata libraries plus disassembly-centric MC infrastructure: `ARMDesc`, `ARMInfo`, `ARMUtils`, `CodeGenTypes`, `MC`, `MCDisassembler`, `Support`.
- `ADD_TO_COMPONENT ARM` attaches it to the ARM target component.

Dependencies and integration role:
- This is the build counterpart to `ARMDisassembler.cpp`; `MCDisassembler` is the key extra dependency compared with the asm parser target.
- It packages the runtime decoder and target registration entrypoint so LLVM tools like objdump-style disassemblers can resolve ARM machine code.

Risks and study notes:
- Link dependencies imply that disassembly depends not just on MC tables but also on ARM utility/info layers and codegen type metadata.
- Like the parser CMake file, behavior is not here, but missing/wrong link components would break generated decode-table consumers or registration.

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMAddressingModes.h`
Purpose: central inline utility header for ARM immediate encodings, shift/addressing mode packing, NEON/MVE modified immediates, and floating-point immediate conversions. It is shared by MC/codegen/disassembler code.

Important symbols and configuration:
- Namespace `llvm::ARM_AM` contains the target’s canonical encoding helpers.
- Core enums:
  - `ShiftOpc`: shift kinds such as `lsl`, `lsr`, `asr`, `ror`, `rrx`, `uxtw`.
  - `AddrOpc`: `add`/`sub`.
  - `AMSubMode`: addressing submodes `ia`, `ib`, `da`, `db`.
- Addressing-mode pack/unpack helpers:
  - Mode 1: `getSORegOpc`, `getSORegOffset`, `getSORegShOp`.
  - Immediate shifter encodings: `getSOImmVal*`, `isSOImmTwoPartVal*`.
  - Thumb-2 immediate encodings: `getT2SOImmVal*`, `isT2SOImmTwoPartVal`, split helpers.
  - Memory addressing encoders for ARM modes 2/3/4/5/5FP16: `getAM2Opc`, `getAM3Opc`, `getAM4ModeImm`, `getAM5Opc`, `getAM5FP16Opc`, with matching accessors.
- NEON/MVE modified-immediate helpers:
  - `createVMOVModImm`, `decodeVMOVModImm`.
  - Validation/encoding for splat immediates: `isNEONi16splat`, `encodeNEONi16splat`, `isNEONi32splat`, `encodeNEONi32splat`.
- FP immediate conversion helpers:
  - `getFPImmFloat`, `getFP16Imm`, `getFP32Imm`, `getFP64Imm`, plus FP16-in-FP32 variant.

Dependencies and integration role:
- Depends on LLVM bit/float/int utilities (`APFloat`, `APInt`, `bit.h`, `MathExtras`).
- This header is directly consumed by disassembly logic to translate raw fields into canonical operand encodings, and likely by asm parsing / instruction selection / printing to keep all sides of the toolchain consistent.
- Because functions are inline and encode target ABI-visible instruction forms, this header is effectively shared semantic infrastructure rather than a passive declaration file.

Risks:
- Many functions use `llvm_unreachable` or `assert`, so callers must pre-validate encodings correctly.
- Immediate encoding helpers are subtle and architecture-specific; mistakes here propagate widely because the same helpers underpin assembly, disassembly, and codegen.
- Some APIs intentionally encode special cases such as “negative zero” via sentinel-style handling elsewhere; readers should track caller conventions, not assume raw arithmetic semantics.

Study notes:
- Treat this file as the canonical vocabulary for ARM immediate/address operand representation inside LLVM.
- The most useful anchors are `getAM2Opc`/`getAM3Opc`/`getAM5Opc` for memory operands and `getSOImmVal`/`getT2SOImmVal` for ARM vs Thumb-2 immediates.
- `decodeVMOVModImm` is especially relevant when studying NEON/MVE constant materialization or disassembly output formatting.
