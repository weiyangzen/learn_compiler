## `sources/llvm-project/llvm/lib/Target/AArch64/AsmParser/CMakeLists.txt`
- Builds `LLVMAArch64AsmParser` from `AArch64AsmParser.cpp`; this is the AArch64 assembly parsing library plugged into the `AArch64` LLVM component.
- Includes parent source/binary dirs, which is typical here because generated `*.inc` files and shared target headers live one level up.
- Link dependencies show its layer boundaries: target metadata/utilities (`AArch64Desc`, `AArch64Info`, `AArch64Utils`, `TargetParser`) plus MC/parser infrastructure (`MC`, `MCParser`, `CodeGenTypes`, `Support`).
- Risk/study note: changes to parser behavior often depend on generated target descriptions outside this file; this CMake only exposes the assembly-parser slice and its link-time contracts.

## `sources/llvm-project/llvm/lib/Target/AArch64/CMakeLists.txt`
- Top-level AArch64 target build manifest: declares the `AArch64` component group, runs TableGen for most generated target artifacts, builds `AArch64CodeGen`, and wires subdirectories for asm parser, disassembler, MC target desc, target info, and utils.
- `set(LLVM_TARGET_DEFINITIONS AArch64.td)` makes all following `tablegen(...)` commands derive from the AArch64 TableGen description; generated outputs cover asm matcher/writer, calling conv, DAG/GlobalISel, register/instr/subtarget info, disassembler tables, pseudo lowering, searchable tables, and exegesis.
- `add_llvm_target(AArch64CodeGen ...)` enumerates the concrete implementation units for SelectionDAG, GlobalISel, passes, scheduling, frame lowering, pointer auth, SME/SVE, stack tagging, etc.; `intrinsics_gen` is the explicit generation dependency.
- Link components show full backend integration: analysis/codegen core, `GlobalISel`, `SelectionDAG`, `AsmPrinter`, `Passes`, `TargetParser`, `TransformUtils`, vector/scalar transforms, plus AArch64 metadata libs.
- Risk/study note: this file is the dependency map for the whole target; if a new `.cpp` or generated `.inc` is missing here, the feature simply will not build or link.

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64Disassembler.cpp`
- Implements the AArch64 MC disassembler front-end plus a large set of hand-written operand/instruction decoders that complement generated decoder tables from `AArch64GenDisassemblerTables.inc`.
- Important symbols: `DecodeSimpleRegisterClass` is the core register-decoding helper; many specialized decoders handle register banks, immediates, branches, load/store forms, SVE/SME classes, pstate/system operands, pointer-auth loads, and tied/writeback operand patterns. `AArch64Disassembler::getInstruction` reads exactly 4 bytes, decodes little-endian 32-bit instructions, and tries primary then fallback decoder tables.
- Dependencies are MC-layer heavy: `MCDisassembler`, `MCDecoder`, `MCInst`, `MCRegisterInfo`, `MCSubtargetInfo`, `TargetRegistry`, `AArch64AddressingModes`, `AArch64BaseInfo`, target info/MC target desc, plus the generated instruction/disassembler tables.
- Integration role: this is the translation layer from raw instruction bits to `MCInst` operands/opcodes, including symbolic-operand hooks via `tryAddingSymbolicOperand`; `LLVMInitializeAArch64Disassembler` registers disassemblers and symbolizers for LE/BE/AArch64_32/ARM64 variants.
- Risks/study notes: correctness depends on many architecture-specific reserved/unpredictable encodings returning `Fail` or `SoftFail` exactly right; the file mixes generic decode helpers with opcode-specific semantic checks, so regressions often come from subtle operand aliasing, writeback hazards, or feature-gated system/SVE/SME encodings rather than tablegen alone.

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64Disassembler.h`
- Declares `AArch64Disassembler`, a thin `MCDisassembler` subclass for this target.
- Key state is `std::unique_ptr<const MCInstrInfo> MCII`; constructor takes ownership of the target’s `MCInstrInfo`.
- Public API is minimal: `getInstruction(...)` for one-instruction decode and `suggestBytesToSkip(...)` for recovery after decode failure.
- Study note: the header shows the disassembler object is intentionally lightweight; almost all real behavior is in the `.cpp` helpers and generated tables.

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64ExternalSymbolizer.cpp`
- Implements `AArch64ExternalSymbolizer::tryAddingSymbolicOperand`, the callback-driven bridge from decoded immediates to symbolic `MCExpr` operands and disassembly comments.
- Important logic splits by use case: branch targets resolve through `SymbolLookUp`; `ADRP`, `ADR`, `ADD{W,X}ri`, and `LDR{W,X}{ui,l}` reconstruct encoded instructions or target-specific reference types expected by Mach-O/`otool`-style callbacks; Mach-O variant kinds are translated by `getMachOSpecifier`.
- Dependencies are MC expression/context APIs (`MCExpr`, `MCBinaryExpr`, `MCUnaryExpr`, `MCSymbolRefExpr`), register encoding via `MCRegisterInfo`, and AArch64 asm info/specifier enums.
- Integration role: this does not decode instructions; it enriches already-decoded `MCInst`s with symbolic operands or comment-stream annotations such as symbol stubs, Objective-C references, literal pools, and page/pageoff forms.
- Risks/study notes: behavior is ABI/object-format sensitive and callback-contract sensitive; the code intentionally returns `false` for some recognized instructions after annotating comments so the InstPrinter still prints raw immediates correctly.

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/AArch64ExternalSymbolizer.h`
- Declares `AArch64ExternalSymbolizer` as an `MCExternalSymbolizer` specialization for AArch64 disassembly.
- Constructor just forwards context, relocation info, and callback hooks to the base class.
- The only target-specific override is `tryAddingSymbolicOperand(...)`, which is where Mach-O/AArch64-specific symbolic formatting lives.
- Study note: the interface shows symbolization is deliberately separated from bit decoding; this helps keep object-format policy out of `AArch64Disassembler` itself.

## `sources/llvm-project/llvm/lib/Target/AArch64/Disassembler/CMakeLists.txt`
- Builds `LLVMAArch64Disassembler` from `AArch64Disassembler.cpp` and `AArch64ExternalSymbolizer.cpp`, and adds it to the `AArch64` component.
- Uses the same parent include directories pattern as the asm parser so generated target headers are visible.
- Link dependencies are target metadata/utilities plus MC disassembly infrastructure: `AArch64Desc`, `AArch64Info`, `AArch64Utils`, `MC`, `MCDisassembler`, `Support`.
- `add_dependencies(... AArch64CommonTableGen)` makes the library wait for shared generated AArch64 tables; without that, the included generated decoder/instr-info files would be missing.

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64CallLowering.cpp`
- This is the GlobalISel call-lowering implementation for AArch64: it lowers formal args, outgoing calls, returns, varargs save areas, `musttail`/tail calls, swifterror, sret demotion, and several ABI corner cases.
- Important symbols: `AArch64IncomingValueAssigner` / `AArch64OutgoingValueAssigner` adapt LLVM CC assignment to AArch64 quirks; `IncomingArgHandler`, `FormalArgHandler`, `CallReturnHandler`, and `OutgoingArgHandler` perform the actual register/stack moves; helpers like `applyStackPassedSmallTypeDAGHack`, `saveVarArgRegisters`, `handleMustTailForwardedRegisters`, `getCallOpcode`, and tail-call eligibility functions encode target-specific ABI policy.
- Dependencies span nearly every codegen layer involved in ABI lowering: calling-convention machinery, `MachineIRBuilder`, `MachineFrameInfo`, `MachineMemOperand`, `TargetRegisterInfo`, ObjC ARC utilities, AArch64 subtarget/function-info/register-info/SME attributes, and `AArch64GISelUtils` for pointer-auth discriminator extraction.
- Integration role: this is the GlobalISel ABI boundary for AArch64. It decides when GISel can stay in control versus `fallBackToDAGISel`, emits target call/return pseudos/opcodes, and records stack-area metadata in `AArch64FunctionInfo` for later frame/tail-call handling.
- Risks/study notes: the file contains many behavior-preserving compatibility hacks with SelectionDAG, especially for small integer stack passing and tail-call reuse of argument space; review Windows Arm64EC, varargs, scalable types/SVE, SME state, pointer authentication, and weak-linkage tail-call restrictions carefully because they all intentionally force fallback or special lowering paths.

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64CallLowering.h`
- Declares the `AArch64CallLowering` target specialization of `CallLowering`.
- Public surface matches the major ABI hooks: `lowerReturn`, `canLowerReturn`, `fallBackToDAGISel`, `lowerFormalArguments`, `lowerCall`, tail-call eligibility, `supportSwiftError`, and `isTypeIsValidForThisReturn`.
- Private API exposes the main internal decomposition: vararg register saving, tail-call lowering, caller/callee ABI compatibility checks, and outgoing-arg tail-call checks; `RegHandler`/`MemHandler` typedefs appear reserved for internal helper shaping.
- Study note: the header is a useful map of which ABI decisions are target-specific versus inherited from generic GlobalISel call-lowering infrastructure.

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64GlobalISelUtils.cpp`
- Implements small AArch64-specific GlobalISel helper routines used across the pipeline rather than in one pass.
- Important functions: `getAArch64VectorSplat`/`getAArch64VectorSplatScalar` extend generic splat detection to `AArch64::G_DUP`; `isCMN` recognizes `0 - y` compare shapes; `tryEmitBZero` rewrites zero `G_MEMSET` to `G_BZERO` when supported/beneficial; `extractPtrauthBlendDiscriminators` cracks pointer-auth discriminator forms into constant/address parts; `changeFCMPPredToAArch64CC` and `changeVectorFCMPPredToAArch64CC` map LLVM FP predicates to AArch64 condition codes.
- Dependencies are generic GISel utilities, target lowering/libcall info, IR compare predicates, and AArch64 condition-code definitions.
- Integration role: these helpers encapsulate repeated pattern-matching and target condition-code translation so call lowering, instruction selection, and combines can share the same logic.
- Risks/study notes: the helpers are small but semantic; predicate mapping and ptrauth discriminator extraction are easy places for silent miscompiles if operand conventions change.

## `sources/llvm-project/llvm/lib/Target/AArch64/GISel/AArch64GlobalISelUtils.h`
- Declares the AArch64 GISel helper namespace and keeps the API narrow and reusable.
- Key declarations mirror the `.cpp`: arithmetic-immediate legality check, vector splat queries, CMN matcher, `G_BZERO` rewrite hook, pointer-auth discriminator extraction, and scalar/vector FP predicate to `AArch64CC` mappings.
- Includes `AArch64AddressingModes.h` and `AArch64BaseInfo.h`, showing these helpers are expected to operate at the target-encoding/condcode level, not just generic GISel IR.
- Study note: `constexpr bool isLegalArithImmed` is a compact encoding rule worth remembering; many immediate-folding decisions elsewhere should line up with this predicate.
