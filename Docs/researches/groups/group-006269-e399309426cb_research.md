## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinter.cpp`
- Purpose: core implementation of `llvm::AsmPrinter`, the machine-code-to-MC/assembly bridge. It owns module/function lifecycle, symbol/section emission, constant lowering, function body printing, metadata sections, aliases/ifuncs, and target/debug/EH handler coordination.
- Important symbols/configuration:
  - CLI flags: `pgo-analysis-map`, `pgo-analysis-map-emit-bb-sections-cfg`, `basic-block-address-map-skip-bb-entries`, `emit-jump-table-sizes-section`, `asm-print-latency`, `stack-usage-file`.
  - `AddrLabelMap` and `AddrLabelMapCallbackPtr`: track `BasicBlock` address-taken labels across deletion/RAUW, preventing dangling block-address references.
  - Lifecycle hooks: `doInitialization`, `SetupMachineFunction`, `emitFunctionHeader`, `emitFunctionBody`, `doFinalization`.
  - Section/symbol emitters: `emitGlobalVariable`, `emitGlobalAlias`, `emitGlobalIFunc`, `emitConstantPool`, `emitJumpTableInfo`, `emitBBAddrMapSection`, `emitPCSections`, `emitStackSizeSection`, `emitCallGraphSection`, `emitPatchableFunctionEntries`.
  - Constant lowering/emission: `lowerConstant`, `emitGlobalConstantImpl`, repeated-byte detection, large-int/FP/vector emission, GOT-equivalent optimization via `computeGlobalGOTEquivs` and `handleIndirectSymViaGOTPCRel`.
- Dependencies visible here: extensive coupling to LLVM IR (`GlobalValue`, `ConstantExpr`, metadata), CodeGen (`MachineFunction`, `MachineInstr`, CFG/profile analyses, GC, stack maps), MC (`MCStreamer`, `MCSection`, `MCSymbol`, `MCExpr`), object-format helpers (`TargetLoweringObjectFile`), and target-specific EH/debug handlers (`DwarfDebug`, `CodeViewDebug`, `WinException`, `WasmException`, `WinCFGuard`).
- Integration role: this is the central assembler-print backend layer. Targets subclass/override pieces like instruction emission, function descriptors, inline-asm details, jump-table lowering, and special section behavior; analysis manager setup helpers at the end wire it into old/new pass managers.
- Risks:
  - Object-format branching is dense and correctness-sensitive: ELF/COFF/Mach-O/XCOFF/AIX/SPIR-V/Wasm all have special paths.
  - Label/range bookkeeping is fragile: `CurrentFnBegin/End`, `MBBSectionRanges`, callsite-end symbols, deleted block labels, and function-size directives must stay consistent.
  - Constant lowering accepts only a restricted `ConstantExpr` subset; unsupported IR initializers become hard errors late in emission.
  - GOT-equivalent optimization mutates emission behavior based on later use accounting; subtle miscounts could cause omitted globals or missed folding.
  - Memtag global rewriting in `doFinalization` mutates IR objects late, including replacement/padding/alignment.
- Study notes:
  - Read in order: module init/finalization, function setup/header/body, then globals/constants.
  - The file mixes policy and mechanics; focus first on high-level control flow, then on format-specific branches.
  - `Handlers`/`EHHandlers` are the extension seam for debug/EH side channels; many “extra” emissions happen through them rather than directly.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinterDwarf.cpp`
- Purpose: DWARF-specific helper layer for `AsmPrinter`, covering encoded-value sizes, DWARF symbol/offset emission, CFI opcode lowering, and DIE/abbrev serialization.
- Important symbols/configuration:
  - `DecodeDWARFEncoding` and `emitEncodingByte` produce readable verbose comments for EH/DWARF pointer encodings.
  - `GetSizeOfEncodedValue`, `emitTTypeReference`, `emitDwarfSymbolReference`, `emitDwarfStringOffset`, `emitDwarfOffset`, `emitDwarfLengthOrOffset`, `emitDwarfUnitLength`, `emitCallSiteOffset`, `emitCallSiteValue`.
  - `emitCFIInstruction(const MCCFIInstruction&)` maps LLVM CFI operations to `MCStreamer` CFI directives, including LLVM-specific vector/register-pair ops.
  - `emitDwarfDIE` and `emitDwarfAbbrev` serialize debug info entries and abbreviation tables.
- Dependencies visible here: `AsmPrinter`, `DIE`, `MachineFunction`, DWARF enums/constants, `MCStreamer`/`MCSymbol`/`MCSection`, and `TargetLoweringObjectFile` for type references.
- Integration role: this file is the DWARF emission backend used by debug/EH producers; it converts already-structured DIE/CFI data into object-format-aware MC output.
- Risks:
  - Offset/reference policy depends on object format and relocation model; `ForceOffset`, COFF `secrel32`, and cross-section-relocation paths must match consumer expectations.
  - `GetSizeOfEncodedValue` only handles a subset of encodings; bad encodings hard-fail via `llvm_unreachable`.
  - DIE emission assumes abbreviations/forms are already valid; malformed DIE state would surface here late.
- Study notes:
  - Pair this with `AsmPrinter.cpp`’s generic emission helpers and with the `Dwarf*` producer classes listed in CMake.
  - The most important boundary is “structured DWARF data in, raw MC directives out”.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/AsmPrinterInlineAsm.cpp`
- Purpose: inline assembly handling for both module-level asm blobs and `INLINEASM`/`INLINEASM_BR` machine instructions, including operand substitution, parser invocation, and diagnostics.
- Important symbols/configuration:
  - `addInlineAsmDiagBuffer` stores inline-asm source in `SourceMgr` and associates source locations through `LocMDNode`.
  - `emitInlineAsm(StringRef, ...)` chooses between raw textual emission and integrated-assembler parsing via `MCAsmParser`/`MCTargetAsmParser`.
  - `EmitInlineAsmStr` expands GCC-style `$N`, `${N:mod}`, `${:special}`, variant groups, dialect switching, and block/MBB label references.
  - `emitInlineAsm(const MachineInstr *)` wraps emission with `#APP`/`#NOAPP`, warns on reserved-register clobbers, and routes the expanded text back through the parser path.
  - Hooks for targets: `PrintSpecial`, `PrintSymbolOperand`, `PrintAsmOperand`, `PrintAsmMemoryOperand`, `emitInlineAsmStart`, `emitInlineAsmEnd`.
- Dependencies visible here: `MachineInstr`, `MachineModuleInfo`, `InlineAsm`, `MCParser`/lexer/target parser, `TargetRegisterInfo`, diagnostics, VFS/IOSandbox, and `TargetMachine`.
- Integration role: this is the translation layer between LLVM inline-asm operands/metadata and actual assembler text or MC parser input. It sits on the boundary between machine IR and target asm syntax.
- Risks:
  - Template expansion is syntax-sensitive and uses fatal errors for malformed placeholders/variant nesting.
  - Dialect handling is partly target-specific; only X86 explicitly flips parser dialect and MASM integer lexing.
  - Reserved-register clobbering is only diagnosed, not prevented.
  - Parser/VFS setup disables sandboxing for real filesystem access in IAS include search.
- Study notes:
  - Separate two flows: raw module asm blobs and `MachineInstr` inline asm.
  - Operand numbering walks `InlineAsm::Flag` descriptors manually; that logic is key for understanding failures in operand substitution.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/ByteStreamer.h`
- Purpose: lightweight abstraction for “emit bytes/comments like AsmPrinter would”, used for DWARF-style byte serialization and hashing without requiring direct `MCStreamer` output.
- Important symbols/configuration:
  - Abstract `ByteStreamer` interface: `emitInt8`, `emitSLEB128`, `emitULEB128`, `emitDIERef`.
  - `APByteStreamer`: forwards to `AsmPrinter`/`OutStreamer`, preserving comments and using padded ULEB for DIE refs.
  - `HashingByteStreamer`: feeds bytes/LEB values into `DIEHash`; `emitDIERef` hashes type references instead of serializing offsets.
  - `BufferByteStreamer`: appends raw bytes into a buffer and optionally keeps a parallel comments vector aligned with emitted bytes.
- Dependencies visible here: `DIEHash`, `AsmPrinter`, `MCStreamer`, LEB128 encoders, `DIE`.
- Integration role: shared emission facade so the same logical DWARF byte stream can be sent to assembler output, a hash accumulator, or an in-memory buffer.
- Risks:
  - Comment alignment in `BufferByteStreamer` is manual and byte-count-based; consumers must respect that convention.
  - `emitDIERef` assumes a 4-byte padded ULEB128 envelope and asserts offset fit.
  - Base destructor is protected; the type is meant for polymorphic use but controlled construction/ownership.
- Study notes:
  - This file is small but conceptually important: it decouples “what bytes would be emitted” from “where they go”.
  - `HashingByteStreamer` shows DWARF hashing is defined over serialized form, not over higher-level DIE objects directly.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/CMakeLists.txt`
- Purpose: defines the `LLVMAsmPrinter` component library build.
- Important configuration:
  - Sources include the generic printer (`AsmPrinter.cpp`), DWARF/CodeView/debug helpers, EH backends, GC printers, and pseudo-probe support.
  - `DEPENDS intrinsics_gen` indicates generated intrinsic headers/data are required.
  - `LINK_COMPONENTS` exposes main library dependencies: `Analysis`, `BinaryFormat`, `CodeGen`, `Core`, `MC`, `MCParser`, `ProfileData`, `Remarks`, `Support`, `Target`, `TargetParser`, plus DWARF/CodeView debug libraries.
- Dependencies/integration role: confirms this directory is a central codegen/output component linking both analysis infrastructure and low-level MC/debug-info subsystems.
- Risks:
  - Broad linkage surface means changes in this area can ripple across codegen, object emission, and debug-info layers.
  - Inclusion of both `MC` and `MCParser` reflects the dual raw-text / integrated-assembler paths seen in `AsmPrinterInlineAsm.cpp`.
- Study notes:
  - This manifest is a good map of nearby implementation files to inspect next: `DwarfDebug.cpp`, `DwarfCFIException.cpp`, `CodeViewDebug.cpp`, and `EHStreamer.cpp`.
