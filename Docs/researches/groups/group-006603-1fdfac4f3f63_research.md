## `sources/llvm-project/llvm/lib/Target/WebAssembly/Disassembler/WebAssemblyDisassembler.cpp`
- Purpose: MC-layer Wasm disassembler that turns raw bytes into `MCInst`s and registers itself for both `wasm32` and `wasm64`.
- Important logic: `nextByte`/`nextLEB`/`parseImmediate` helpers decode byte, LEB128, and fixed-width immediates; `getInstruction` uses `WebAssemblyGenDisassemblerTables.inc`, handles prefix opcodes, memarg+memorder packing, block signatures, `br_table`, `try_table` catch lists, and typed `select` valtype vectors.
- Integration/risk/study notes: depends on `BinaryFormat/Wasm`, `MCDisassembler`, `MCSymbolWasm`, and MC type utilities; `onSymbolStart` prints section/function metadata and `.local` directives directly to `outs()`, which is a notable side effect; unknown/unsupported operand kinds and malformed encodings fail or `llvm_unreachable`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyCallLowering.cpp`
- Purpose: GlobalISel call/return/formal-argument lowering for Wasm, translating LLVM call ABI shapes into Wasm-specific machine pseudos such as `ARGUMENT_*`, `RETURN`, and `CALL`.
- Important symbols: `callingConvSupported`, `extendOpFromFlags`, `getLLTForWasmMVT` (special-cases `externref`/`funcref` address spaces), `buildWasmArgument`, and the four main methods `canLowerReturn`, `lowerReturn`, `lowerFormalArguments`, `lowerCall`.
- Integration/risk/study notes: depends on `WebAssemblyTargetLowering`, `WebAssemblyFunctionInfo`, `WasmAddressSpaces`, and generic `CallLowering` helpers like `splitToValueTypes`/`buildCopyToRegs`; direct calls only are supported here, while indirect calls, tail calls, varargs calls, and `swiftcc` calls are rejected; split/merge logic is repeated across args and returns, so ABI changes must stay synchronized.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyCallLowering.h`
- Purpose: declaration surface for the Wasm `CallLowering` specialization.
- Important symbols: `WebAssemblyCallLowering` overrides `canLowerReturn`, `lowerReturn`, `lowerFormalArguments`, and `lowerCall`.
- Integration/risk/study notes: header is thin; the actual ABI policy lives entirely in the `.cpp`, so this file mainly marks the GlobalISel extension points.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyInstructionSelector.cpp`
- Purpose: Wasm GlobalISel instruction selector wrapper around TableGen-generated matcher code.
- Important logic: `select` early-outs for already-selected instructions, delegates to `selectImpl` from `WebAssemblyGenGlobalISel.inc`, and manually handles `G_IMPLICIT_DEF` by rewriting it to target `IMPLICIT_DEF` and constraining the destination register class.
- Integration/risk/study notes: depends on `WebAssemblyRegisterBankInfo`, `WebAssemblyInstrInfo`, `WebAssemblyRegisterInfo`, and generated predicate/matcher tables; visible custom fallback is minimal, so unsupported generic opcodes simply fail selection.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyLegalizerInfo.cpp`
- Purpose: GlobalISel legality policy for Wasm scalar integer and floating-point generic ops.
- Important logic: `getActionDefinitionsBuilder` marks integer arithmetic, shifts, population/zero-count ops, extensions/truncations, and float ops as legal/widened/clamped/lowered; `G_SEXT_INREG` is custom if the subtarget has sign-extension instructions.
- Integration/risk/study notes: depends on `WebAssemblySubtarget` and `LegalizerHelper`; `legalizeCustom` only preserves 8/16-bit sign-extend and 32->64 sign-extend as true Wasm legal cases, lowering everything else; visible rules omit vectors/reference types, so those are either unsupported here or handled elsewhere.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyLegalizerInfo.h`
- Purpose: declaration of the Wasm `LegalizerInfo` subclass.
- Important symbols: constructor taking `WebAssemblySubtarget`, plus `legalizeCustom`.
- Integration/risk/study notes: simple header; the key study value is that Wasm uses a custom legalization hook, not just declarative tables.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyPostLegalizerCombiner.cpp`
- Purpose: post-legalization GlobalISel combiner pass for Wasm generic MIs, intended to preserve legality.
- Important logic: generated rule machinery comes from `WebAssemblyGenPostLegalizeGICombiner.inc`; the pass wires in `GISelValueTracking`, dominators, and CSE, runs only on legalized functions, and forces single-pass combining (`MaxIterations = 1`, `ObserverLevel::SinglePass`).
- Integration/risk/study notes: legalizer already does DCE, so full DCE is disabled here; optimization is conditional on codegen opt level and `skipFunction`; most behavior is hidden in generated combiner rules, not in this source.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyPreLegalizerCombiner.cpp`
- Purpose: pre-legalization GlobalISel combiner pass for Wasm.
- Important logic: structurally mirrors the post-legalizer combiner, but runs before legalization, uses `CombinerHelper(..., IsPreLegalize=true, ...)`, and enables full DCE because dead generic instructions may still exist.
- Integration/risk/study notes: depends on generated `WebAssemblyGenPreLegalizeGICombiner.inc`; compile-time is bounded by single-pass/no fixed-point iteration, so profitability is secondary to speed.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyRegisterBankInfo.cpp`
- Purpose: register-bank mapping policy for Wasm GlobalISel.
- Important logic: uses generated mapping when available for non-generic/non-copy instructions, otherwise infers operand bank from `LLT` kind+bitwidth and maps only to four partial mappings: `I32`, `I64`, `F32`, `F64`; no partial mappings are attempted.
- Integration/risk/study notes: depends on `MachineRegisterInfo`, `TargetRegisterInfo`, and `WebAssemblyGenRegisterBank.inc`; unsupported or untyped operands return invalid mappings, and visible code does not cover vector or reference-type banks, which is a key limitation to verify against the rest of the backend.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/GISel/WebAssemblyRegisterBankInfo.h`
- Purpose: declaration of the Wasm register-bank info classes.
- Important symbols: generated `WebAssemblyGenRegisterBankInfo` base and final `WebAssemblyRegisterBankInfo::getInstrMapping`.
- Integration/risk/study notes: mostly boilerplate around the generated register-bank definitions.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyDesc` MC/target-description component.
- Important configuration: compiles asm backend, inst printer, asm info, code emitter, target desc, type utilities, target streamer, and wasm object writer; links `CodeGenTypes`, `MC`, `Support`, `TargetParser`, and `WebAssemblyInfo`.
- Integration/risk/study notes: this is the MC-layer bundle consumed by assembler/disassembler/object emission paths.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyAsmBackend.cpp`
- Purpose: Wasm `MCAsmBackend` implementation for fixup metadata, nop emission, and object-writer creation.
- Important logic: `getFixupKind` maps textual relocation names from `WasmRelocs.def`, `getFixupKindInfo` defines four custom LEB fixups, `applyFixup` records relocations for unresolved values and ORs the encoded bytes into the fragment, `writeNopData` emits opcode `Nop`.
- Integration/risk/study notes: depends on `MCWasmObjectWriter` and Wasm fixup kinds; fixups are treated as padded byte fields with no special flags, and overflow/range validation is not visible here.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyFixupKinds.h`
- Purpose: declares Wasm-specific MC fixup kinds.
- Important symbols: `fixup_sleb128_i32`, `fixup_sleb128_i64`, `fixup_uleb128_i32`, `fixup_uleb128_i64`, plus `NumTargetFixupKinds`.
- Integration/risk/study notes: these are the bridge between symbolic MC operands and Wasm relocation/object-writing logic.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyInstPrinter.cpp`
- Purpose: prints `MCInst` objects as Wasm text assembly, including optional control-flow annotations.
- Important logic: special-cases `call_indirect`/`ret_call_indirect` operand order, prints variadic defs/uses, tracks block/loop/try nesting via `ControlFlowStack`, `TryStack`, and `EHInstStack`, and formats special operands like p2align, memorder, signatures, catch lists, and valtype lists.
- Integration/risk/study notes: depends on generated `WebAssemblyGenAsmWriter.inc`, `WebAssemblyMCTypeUtilities`, and `MCSymbolWasm`; annotation logic is stateful and comment-stream dependent, so mismatches degrade into comments rather than structural errors; disassembler-created typeindex symbols may print as `unknown_type`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyInstPrinter.h`
- Purpose: declaration of the Wasm MC instruction printer and its annotation state.
- Important symbols: stacks for control flow and EH, `printOperand`, `printBrList`, `printWebAssemblyP2AlignOperand`, `printWebAssemblyMemOrderOperand`, `printWebAssemblySignatureOperand`, `printCatchList`, `printTypeList`.
- Integration/risk/study notes: the public helper surface matches what TableGen-generated asm writer code calls.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCAsmInfo.cpp`
- Purpose: configures Wasm assembly syntax and assembler properties.
- Important configuration: sets pointer size from triple, uses `.skip` as zero directive, `.int8/.int16/.int32/.int64` data directives, log2-style alignments, debug-info support, no exception personality format, and installs `@TYPEINDEX/@TBREL/@MBREL/@TLSREL/@GOT/...` specifiers.
- Integration/risk/study notes: `MaxInstLength` is explicitly left unresolved in a TODO.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCAsmInfo.h`
- Purpose: declares Wasm MC asm info and the `Specifier` enum used in MC expressions/relocations.
- Important symbols: `WebAssemblyMCAsmInfo`, `WebAssembly::Specifier` values like `S_FUNCINDEX`, `S_GOT`, `S_MBREL`, `S_TBREL`, `S_TLSREL`, `S_TYPEINDEX`.
- Integration/risk/study notes: these specifiers are consumed by asm printing, code emission, and relocation selection.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCCodeEmitter.cpp`
- Purpose: encodes Wasm `MCInst`s into binary bytes and fixups.
- Important logic: emits opcode bytes from TableGen-generated `getBinaryCodeForInstr`, handles prefixed opcodes, special br_table count emission, combined memarg+memorder encoding, valtype-vector emission for typed select, and symbolic operands via padded LEB fixups with Wasm-specific fixup kinds.
- Integration/risk/study notes: depends on `MCFixup`, `MCInstrInfo`, LEB128 helpers, and generated `WebAssemblyGenMCCodeEmitter.inc`; `getEncodedMemOrder` uses opcode-name string matching for RMW/CMPXCHG cases, which is brittle; malformed operand shapes lead to asserts or fatal errors.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTargetDesc.cpp`
- Purpose: central MC-layer registration for Wasm targets.
- Important logic: builds/registers `MCAsmInfo`, `MCInstrInfo`, `MCRegisterInfo`, `MCInstPrinter`, `MCCodeEmitter`, `MCAsmBackend`, `MCSubtargetInfo`, and object/asm/null target streamers for both wasm32 and wasm64; defaults empty CPU to `"generic"`.
- Integration/risk/study notes: this is the static-init entrypoint `LLVMInitializeWebAssemblyTargetMC`; syntax variant is fixed to `0`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTargetDesc.h`
- Purpose: umbrella MC target-description header shared across the Wasm backend.
- Important symbols/configuration: declares operand types, operand target flags (`MO_GOT`, `MO_MEMORY_BASE_REL`, `MO_CATCH_BLOCK_SIG`, etc.), emitted-opcode helpers, generated register/instruction/subtarget enums, stackified-register helpers, opcode classifiers (`isConst`, `isArgument`, `isCallDirect`, `isMarker`, ...), and `GetDefaultP2Align`.
- Integration/risk/study notes: many switch-based classifier helpers must stay aligned with TableGen opcode definitions; `GetDefaultP2Align` `llvm_unreachable`s on non-memory ops, so callers must already know operand class.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTypeUtilities.cpp`
- Purpose: MC-side string/type/signature utilities for Wasm value types.
- Important logic: `parseType`, `parseBlockType`, `anyTypeToString`, `typeListToString`, `signatureToString`, and `regClassToValType`.
- Integration/risk/study notes: depends on `BinaryFormat/Wasm` and generated register-class IDs; coverage is explicit to visible scalar/ref/v128 types, and unknown inputs collapse to `Invalid`/`"invalid_type"`.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCTypeUtilities.h`
- Purpose: declaration of MC-level type utilities plus the `BlockType` enum used in block signatures.
- Important symbols: `BlockType::{Void,I32,I64,F32,F64,V128,Externref,Funcref,Exnref,Multivalue}`, `isRefType`, parse/stringify helpers, `regClassToValType`.
- Integration/risk/study notes: comments document the backend’s current assumptions around multivalue block emission, which matter for exception-handling lowering.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyTargetStreamer.cpp`
- Purpose: implements target-specific asm/object streamer hooks for Wasm directives.
- Important logic: asm streamer prints `.local`, `.functype`, `.globaltype`, `.tabletype`, `.tagtype`, import/export directives, and `.indidx`; wasm-object streamer encodes grouped locals as vec-of-local-entries and leaves `.indidx` unimplemented.
- Integration/risk/study notes: depends on `MCSymbolWasm` and type utilities; binary output only implements the pieces needed for object emission here, while many symbolic declarations are no-ops in the wasm streamer.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyTargetStreamer.h`
- Purpose: declares the abstract Wasm target streamer interface and asm/wasm/null implementations.
- Important symbols: virtual hooks for `.local`, `.functype`, `.indidx`, `.globaltype`, `.tabletype`, `.tagtype`, `.import_module`, `.import_name`, `.export_name`.
- Integration/risk/study notes: `WebAssemblyAsmPrinter` relies on this interface for text/binary declaration emission; the null streamer intentionally swallows everything.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyWasmObjectWriter.cpp`
- Purpose: maps MC fixups and symbol specifiers to concrete Wasm relocation types.
- Important logic: `getRelocType` first handles expression specifiers like `S_GOT`, `S_TBREL`, `S_TLSREL`, `S_MBREL`, `S_TYPEINDEX`, `S_FUNCINDEX`, then falls back to fixup kind plus symbol/section classification for `fixup_*` and `FK_Data_4/8`.
- Integration/risk/study notes: depends on correct `MCSymbolWasm` typing from earlier passes; several 64-bit/global/section-offset cases are explicitly unimplemented or unreachable, so feature growth must touch this file.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyInfo` component.
- Important configuration: compiles only `WebAssemblyTargetInfo.cpp`, links `MC` and `Support`, and depends on `WebAssemblyCommonTableGen`.
- Integration/risk/study notes: this is the minimal target-registration layer beneath the heavier MC/codegen components.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/WebAssemblyTargetInfo.cpp`
- Purpose: registers the `wasm32` and `wasm64` LLVM `Target` singletons.
- Important logic: `LLVMInitializeWebAssemblyTargetInfo` installs names/descriptions via `RegisterTarget`; generated instruction-map helpers are included at the bottom so CodeGen and MC can share opcode mapping routines.
- Integration/risk/study notes: the actual opcode mapping bodies are hidden in generated code, not hand-written here.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/TargetInfo/WebAssemblyTargetInfo.h`
- Purpose: public declarations for Wasm target registration and shared opcode-mapping helpers.
- Important symbols: `getTheWebAssemblyTarget32`, `getTheWebAssemblyTarget64`, `WebAssembly::getStackOpcode`, `getRegisterOpcode`, `getWasm64Opcode`.
- Integration/risk/study notes: this is the cross-subsystem target entry header used by MC, AsmPrinter, and disassembler code.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/CMakeLists.txt`
- Purpose: builds the `LLVMWebAssemblyUtils` helper library.
- Important configuration: currently contains `WebAssemblyTypeUtilities.cpp` and links `CodeGen`, `CodeGenTypes`, `Core`, `MC`, `Support`, and `WebAssemblyDesc`.
- Integration/risk/study notes: shows the intended split between pure MC utilities and CodeGen-aware utility code.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WasmAddressSpaces.h`
- Purpose: defines Wasm-specific LLVM IR address spaces used by the backend.
- Important symbols: `WASM_ADDRESS_SPACE_DEFAULT`, `WASM_ADDRESS_SPACE_VAR`, `WASM_ADDRESS_SPACE_EXTERNREF`, `WASM_ADDRESS_SPACE_FUNCREF`, plus helpers `isDefaultAddressSpace`, `isWasmVarAddressSpace`, `isValidAddressSpace`.
- Integration/risk/study notes: `isValidAddressSpace` only treats default and var as valid, excluding `externref`/`funcref`; that asymmetry is intentional-looking and worth tracing in callers.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WebAssemblyTypeUtilities.cpp`
- Purpose: CodeGen-side type conversion helpers between LLVM/SelectionDAG types and Wasm symbol metadata.
- Important logic: `parseMVT`, `toValType`, and `wasmSymbolSetType`, which classifies a symbol as Wasm table or global based on LLVM IR type plus legalized `MVT`s.
- Integration/risk/study notes: depends on generated register info and `MCSymbolWasm`; duplicate `"i64"` case in `parseMVT` is harmless but noisy; aggregate globals are rejected, so global typing support is intentionally narrow.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/Utils/WebAssemblyTypeUtilities.h`
- Purpose: declares LLVM IR type predicates and CodeGen-side Wasm type utilities.
- Important symbols: `isWebAssemblyExternrefType`, `isWebAssemblyFuncrefType`, `isWebAssemblyReferenceType`, `isWebAssemblyTableType`, `parseMVT`, `toValType`, `wasmSymbolSetType`.
- Integration/risk/study notes: this header is the bridge from IR-level pointer/array encodings to MC symbol typing.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssembly.h`
- Purpose: top-level backend interface header for Wasm passes and GlobalISel/ISel factories.
- Important symbols: pass constructors/initializers spanning IR transforms, GlobalISel combiners/selector, DAG isel followups, and late CFG/local/register passes; also defines `WebAssembly::TargetIndex` pseudo-addressing tags.
- Integration/risk/study notes: broad umbrella include; changes here ripple across the pass pipeline and backend initialization.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssembly.td`
- Purpose: root TableGen description of the Wasm target.
- Important configuration: defines subtarget features (`atomics`, `multivalue`, `reference-types`, `tail-call`, etc.), processor models (`mvp`, `generic`, `lime1`, `bleeding-edge`), register-bank/includes, pointer register remapping for wasm64, and asm parser/writer/target records.
- Integration/risk/study notes: generated MC, register, instruction, and GlobalISel artifacts in this subset ultimately derive from this file and its includes; processor feature bundles encode backend policy, not just ISA facts.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAddMissingPrototypes.cpp`
- Purpose: module pass that repairs Clang-emitted prototypeless C declarations for Wasm’s strict signature model.
- Important logic: finds declarations tagged `no-prototype`, walks users through bitcasts to collect direct `CallBase`s, chooses the first observed call-site `FunctionType` as the replacement prototype, warns on conflicts, creates a replacement function, strips the attribute, and rewrites all uses.
- Integration/risk/study notes: unsupported declaration shapes are fatal; conflicting call signatures are only warned about, not reconciled; if no calls exist, the fallback is a zero-arg non-vararg signature.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyArgumentMove.cpp`
- Purpose: machine pass that repositions `ARGUMENT_*` pseudos to the top of the entry block after scheduling.
- Important logic: scans entry block for the first non-argument instruction, then splices any later argument pseudos back before that point.
- Integration/risk/study notes: this is a workaround for LLVM not modeling virtual live-ins directly; it assumes all argument pseudos belong in the entry block and only repairs that block.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAsmPrinter.cpp`
- Purpose: main Wasm `AsmPrinter`, responsible for converting machine code into Wasm text/object emission plus Wasm-specific declarations and custom sections.
- Important logic: emits function/global/table/tag typing, `.functype`/`.local` declarations, Emscripten invoke-name remapping, producer and target-feature custom sections, annotation-based function-attribute custom sections, function signatures/locals, and per-instruction MC lowering while skipping pseudos like `ARGUMENT_*`, `COMPILER_FENCE`, and synthetic catch-clause markers.
- Integration/risk/study notes: depends on `WebAssemblyTargetStreamer`, `WebAssemblyMCInstLower`, `WebAssemblyFunctionInfo`, runtime libcall signatures, target info, and type utilities; symbol typing here must match relocation logic in the object writer; visible TODO: wasm-var globals with initializers do not actually emit initializer contents yet.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyAsmPrinter.h`
- Purpose: declaration of the Wasm `AsmPrinter` subclass and its helper methods/state.
- Important symbols: cached `Subtarget`, `MRI`, `MFI`, `signaturesEmitted`, plus helpers like `getTargetStreamer`, `getMCSymbolForFunction`, `getOrCreateWasmSymbol`, and `emitDecls`.
- Integration/risk/study notes: the implementation relies heavily on persistent per-function/per-module state, so this header marks the key ownership points.

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyCFGSort.cpp`
- Purpose: machine pass that reorders CFG blocks into a topological, region-respecting order suitable for Wasm structured control flow.
- Important logic: computes predecessor counts while ignoring loop backedges, uses preferred and ready priority queues, tracks active loop/EH sort regions via `SortRegionInfo`, defers blocks not dominated by the current region header, updates terminators against original layout successors, and asserts strong region-nesting invariants in debug builds.
- Integration/risk/study notes: depends on dominators, loop info, `WebAssemblyExceptionInfo`, and `WebAssemblySortRegion`; EH-pad-first sorting is a deliberate heuristic to reduce unwind-target mismatches, and `-wasm-disable-ehpad-sort` exists only for testing those edge cases.
