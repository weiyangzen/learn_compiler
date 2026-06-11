## `sources/llvm-project/llvm/utils/TableGen/Basic/VTEmitter.cpp`
- Purpose: TableGen backend `gen-vt` that emits value-type metadata fragments from `ValueType` records, including per-type attributes, contiguous enum ranges, vector attributes, and LLVM IR type construction helpers.
- Important symbols: `VTEmitter::run`, helper `vTtoGetLlvmTyString`, local `VTRange`, and `UpdateVTRange`. Output is gated by preprocessor selectors `GET_VT_ATTR`, `GET_VT_RANGES`, `GET_VT_VECATTR`, and `GET_VT_EVT`.
- Configuration/logic: Records are sorted by `LessRecordByID()` so emitted value types preserve declaration order; this is required so computed `VTRanges` remain contiguous. `VTsByNumber` is hard-sized to 512 and guarded by `assert(Number < ... )`, implying generated `ValueType` IDs must fit `uint16_t` and current table size assumptions.
- Dependencies: Uses `RecordKeeper`/`Record` APIs heavily for flags like `isVector`, `isScalable`, `isRISCVVecTuple`, `isNormalValueType`, `isCheriCapability`, and fields like `ElementType`, `LLVMName`, `Size`, `NF`, `nElem`.
- Integration role: Feeds foundational type information into other TableGen-generated code and build steps; `Common/CMakeLists.txt` explicitly depends on `vt_gen`, matching this file’s role as a bootstrap/basic emitter.
- Risks: Several `llvm_unreachable("Unhandled case")` paths mean unexpected type categories or unsupported FP sizes will hard-fail generation. Range tracking asserts on gaps, so adding new `ValueType` records out of expected grouped order can break generation.
- Study notes: The integer/FP “kind strength” values in `GET_VT_ATTR` use `Name[0] == 'i'/'f' ? 3 : 1`, so emitted metadata distinguishes canonical integer/float naming from other integer/FP-like types. RISC-V vector tuples are treated specially and mapped to `TargetExtType`.

## `sources/llvm-project/llvm/utils/TableGen/CMakeLists.txt`
- Purpose: Top-level CMake wiring for TableGen utilities, splitting bootstrapping support into `Basic` and reusable backend support into `Common`, then defining `llvm-min-tblgen` and `llvm-tblgen`.
- Important configuration: `add_subdirectory(Basic)` and `add_subdirectory(Common)` establish the two-stage build. `llvm-min-tblgen` is intentionally limited and built from `llvm-min-tblgen.cpp` plus `obj.LLVMTableGenBasic`; `llvm-tblgen` adds the full emitter list plus `obj.LLVMTableGenCommon`.
- Dependency model: Comments document the bootstrap constraint: `llvm-min-tblgen` must not depend on `TableGenCommon` because `TableGenCommon` itself depends on outputs from the minimal generator, including value types. `intrinsics_gen` is an explicit dependency for `llvm-tblgen`.
- Integration role: This file defines which emitters are present in the full tool, including `CTagsEmitter.cpp`, `CallingConvEmitter.cpp`, `CodeEmitterGen.cpp`, and `CodeGenMapTable.cpp`. It is the build-level index for backend availability.
- Risks: The object-library split is subtle; moving shared sources out of `LLVMTableGenBasic` into the wrong target can cause duplicate compilation or bootstrap cycles. The note about at least one direct source being required reflects CMake linker/toolchain inference sensitivity.
- Study notes: This file is the quickest way to see which generators are available in minimal vs full TableGen and which components are considered bootstrap-safe.

## `sources/llvm-project/llvm/utils/TableGen/CTagsEmitter.cpp`
- Purpose: TableGen backend `gen-ctags` that emits a ctags-compatible index of TableGen classes and definitions.
- Important symbols: `Tag` stores identifier, buffer path, and line; `CTagsEmitter::run` collects/sorts/emits; `CTagsEmitter::locate` chooses the first source location from `Record::getLoc()`.
- Dependencies: Relies on global `SrcMgr` state from TableGen parsing, plus `MemoryBuffer`, `SourceMgr`, `RecordKeeper`, and `Record`. Sorting uses tuple order `(Id, BufferIdentifier, Line)`.
- Integration role: Produces editor/navigation tooling output rather than compiler/runtime metadata. It indexes both full definitions and forward declarations for classes.
- Risks: `locate` falls back to default `SMLoc()` if no locations exist; downstream `Tag` construction assumes `SrcMgr.FindBufferContainingLoc(Location)` is meaningful, so malformed or synthetic records could be brittle. Output is line-number based, not search-pattern based, so edits can stale cached tags quickly.
- Study notes: Output header is classic ctags format 1 with sorted flag set. Definitions and classes share the same flat namespace in the output; no extra kind field is emitted.

## `sources/llvm-project/llvm/utils/TableGen/CallingConvEmitter.cpp`
- Purpose: TableGen backend `gen-callingconv` that generates calling-convention assignment functions and auxiliary argument-register lists from `CallingConv` records.
- Important symbols: `CallingConvEmitter::run`, `emitCallingConv`, `emitAction`, `emitArgRegisterLists`, `getQualifiedRegisterName`, and helper `emitCCHeader`. State includes `AssignedRegsMap`, `AssignedSwiftRegsMap`, `DelegateToMap`, `CurrentAction`, `SwiftAction`, and a `Counter` for unique temporary names.
- Configuration/logic: The emitter first declares prototypes for non-custom CCs, then emits bodies, then optionally emits register-list data behind an `#else` paired with `!defined(GET_CC_REGISTER_LISTS)`. `SwiftAction` is inferred from superclass names beginning with `CCIfSwift`.
- Dependencies: Consumes `CallingConv`/action records via `Record` APIs, register metadata via `CodeGenTarget` and `CodeGenRegisters`, and generated C++ APIs such as `CCState::AllocateReg`, `AllocateStack`, `HandleByVal`, and `CCValAssign::*`.
- Integration role: Converts declarative calling-convention DSL actions into target-specific C++ lowering logic, including delegation across CCs and exported arrays like `<CCName>_ArgRegs` and `<CCName>_Swift_ArgRegs`.
- Risks: Action dispatch is stringly/class-name driven; unknown subclasses hit `PrintFatalError`. `CCAssignToRegWithShadow` enforces equal shadow-list length and fails hard otherwise. Delegation merging in `emitArgRegisterLists` is iterative and assumes reducible dependency structure; unresolved cycles or unexpected graph shapes would leave incomplete register propagation.
- Study notes: `emitAction` covers predicate wrappers (`CCIfType`, `CCIf`), register/stack assignment, promotion/bitcast/truncation/pass-indirect, byval handling, delegation, and custom hooks. Register names can come from either `DefInit` or `StringInit`, with string operands validated against known registers.

## `sources/llvm-project/llvm/utils/TableGen/CodeEmitterGen.cpp`
- Purpose: TableGen backend `gen-emitter` that generates machine-code encoding logic: `getBinaryCodeForInstr()` and optional `getOperandBitOffset()`.
- Important symbols: `CodeEmitterGen::run`, `getInstructionCases`, `addInstructionCasesForEncoding`, `addCodeToMergeInOperand`, `emitInstructionBaseValues`, `emitCaseMap`, `getVariableBit`. Core state is `BitWidth` and `UseAPInt`.
- Configuration/logic: Supports two encoding modes. Fixed-width encodings use `uint64_t`; wider encodings use `APInt`. It also supports per-hardware-mode `EncodingInfos`, selecting `InstBitsByHw` via `MCSubtargetInfo::HwMode_EncodingInfo`.
- Dependencies: Uses `CodeGenTarget`, `CodeGenInstruction`, `CodeGenHwModes`, `InfoByHwMode`, `VarLenCodeEmitterGen`, TableGen `BitsInit`/`VarBitInit`/`VarInit`, and runtime interfaces like `getMachineOpValue`, `reportUnsupportedInst`, `reportUnsupportedOperand`, and optional per-operand encoder methods / `PostEncoderMethod`.
- Integration role: This is the binary-tooling-critical path from declarative `Inst` bit patterns to target `MCCodeEmitter` implementations. It also emits operand-bit-offset metadata used by targets that need precise operand placement information.
- Risks: Missing operand names in `Inst` patterns cause generation errors. Bit merging assumes operand fragments can be reconstructed by scanning `BitsInit`; unusual nonconcrete layouts or naming mismatches will fail. Hardware-mode switching duplicates logic and depends on exact `EncodingInfos` completeness. `FirstSupportedOpcode` assumes the numbered instruction list is contiguous and ordered enough for table indexing.
- Study notes: The case-body uniquing (`CaseMapT`) is a code-size optimization: multiple opcodes or HwModes sharing identical emitted logic collapse into one `switch` body. Little-endian encoding support is handled early by `Target.reverseBitsForLittleEndianEncoding()`.

## `sources/llvm-project/llvm/utils/TableGen/CodeGenMapTable.cpp`
- Purpose: Implements `EmitMapTable`, generating instruction-relation lookup tables from declarative `InstrMapping` records.
- Important symbols: `InstrMap` parses mapping metadata (`FilterClass`, `RowFields`, `ColFields`, `KeyCol`, `ValueCols`). `MapTableEmitter` builds `RowInstrMap`, identifies key instructions, resolves column matches, emits enums, binary-search tables, and query functions.
- Configuration/logic: `RowFields` define row grouping, `ColFields` define column discriminators, `KeyCol` identifies source/key instructions, and `ValueCols` list requested related forms. Generated lookup functions return related opcodes or `-1`.
- Dependencies: Consumes `CodeGenTarget`, `CodeGenInstruction`, `RecordKeeper`, `Record`, `Init`, `ListInit`, plus support helpers like `IfDefEmitter` and `NamespaceEmitter`. Sorting/order for emitted tables follows `Target.getInstructions()`, so binary search depends on that sequence being opcode-ordered.
- Integration role: Produces instruction-rewrite/query helpers in `XXXGenInstrInfo.inc`, enabling target code to map between related opcodes such as unpredicated and predicated forms.
- Risks: Matching is string/value based through `getAsUnquotedString()`, so correctness depends on normalized field rendering. Multiple matches for a row/column are fatal. Missing row-field values or malformed `ValueCols` shape are also fatal. Null column matches are allowed and emitted as `INSTRUCTION_LIST_END`, so callers must tolerate sparse relations.
- Study notes: `emitEnums` aggregates column-field values across all `InstrMapping` records, creating shared enums like `PredSense_true`; this means independently defined mappings still contribute to a common enum namespace.

## `sources/llvm-project/llvm/utils/TableGen/Common/AsmWriterInst.cpp`
- Purpose: Parses an instruction’s asm-format string into a sequence of printable operand actions used by asm-writer generators.
- Important symbols: `AsmWriterOperand::getCode`, `AsmWriterInst::AsmWriterInst`, `AsmWriterInst::MatchesAllButOneOp`, helper `isIdentChar`.
- Parsing behavior: The constructor tokenizes literal text, escapes, `$name`, `${name}`, `${name:modifier}`, `${:feature}`, and `$$`. Literal text is normalized for newline, tab, quotes, and backslashes. Parsed machine operands record printer method, MI operand number, modifier, and PC-relative flag.
- Dependencies: Uses `CodeGenInstruction` and its operand metadata (`FlattenAsmStringVariants`, `Operands.getOperandNamed`, `PrinterMethodName`, `OperandType`, `MIOperandNo`), plus TableGen error reporting for malformed asm strings.
- Integration role: This is shared backend support used by asm-writer emission code to turn declarative asm strings into executable C++ output statements.
- Risks: Unsupported escapes or malformed brace/modifier syntax hard-fail generation. Operand lookup assumes every referenced variable name exists in the instruction’s operand list. Comments note that parser feature changes must be mirrored in `AsmPrinter::printInlineAsm`, so divergence is a maintenance hazard.
- Study notes: `getCode` emits raw C++ snippets, not structured IR. The final synthetic operand `"return;"` marks end-of-printer sequence. `MatchesAllButOneOp` supports emitter deduplication/compression by identifying nearly identical print patterns.

## `sources/llvm-project/llvm/utils/TableGen/Common/AsmWriterInst.h`
- Purpose: Declares the lightweight representation used by asm-writer parsing/emission: `AsmWriterOperand` and `AsmWriterInst`.
- Important symbols: `AsmWriterOperand::OpType`, fields `MIOpNo`, `Str`, `MiModifier`, `PCRel`, comparison operators, `getCode`; `AsmWriterInst` fields `Operands`, `CGI`, `CGIIndex`, constructor, `MatchesAllButOneOp`, and private `AddLiteralString`.
- Dependencies: Only forward-declares `CodeGenInstruction`; implementation lives in the paired `.cpp`. This header is part of `LLVMTableGenCommon`.
- Integration role: Defines the in-memory ABI between asm string parsing and the higher-level asm-writer generators. `AddLiteralString` coalesces adjacent literal fragments to reduce emitted operand count.
- Risks: `MatchesAllButOneOp`’s documented comment says “Otherwise return ~0” while implementation in `.cpp` distinguishes identical (`~0U`) from multiple mismatches (`~1U`), so the header comment is lossy relative to behavior.
- Study notes: `PCRel` is preserved at operand level, allowing `getCode` to optionally pass `Address` when generating printer calls.

## `sources/llvm-project/llvm/utils/TableGen/Common/CMakeLists.txt`
- Purpose: Builds `LLVMTableGenCommon`, the reusable object/static library containing most shared TableGen backend support.
- Important configuration: Links `Support` and `TableGen`, includes source files for GlobalISel support plus core helpers like `AsmWriterInst.cpp`, `CodeGenInstruction.cpp`, `CodeGenTarget.cpp`, `InstructionEncoding.cpp`, and `VarLenCodeEmitterGen.cpp`.
- Dependency model: `LINK_LIBS LLVMTableGenBasic` shows the layering: `Common` sits above `Basic`. `DEPENDS vt_gen intrinsics_gen` confirms generated value-type and intrinsic data are prerequisites for this library.
- Integration role: The full `llvm-tblgen` target consumes `obj.LLVMTableGenCommon`; this CMake file defines the compilation unit boundary for backend-shared logic versus bootstrap-safe basics.
- Risks: Because this is an object library used by `llvm-tblgen`, source placement matters for duplicate compilation and bootstrap cycles. The explicit public include directory allows headers as `"Common/*.h"`, so path stability matters to downstream includes.
- Study notes: The comment explains the central build distinction from `Basic`: `Common` is allowed to depend on `vt_gen`, which matches code like `Types.cpp` and other components needing generated value-type artifacts.
