## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.cpp`
Purpose: main implementation of LLVM’s DWARF debug emitter in `AsmPrinter`. It translates IR/MIR debug metadata plus machine-level layout into `.debug_info`, loc/range lists, line tables, pub/accel tables, macros, split-DWARF artifacts, and call-site info.

Important symbols/configuration:
- Many hidden `cl::opt`s gate behavior: range base specifiers, aranges, type units, split-DWARF cross-CU refs, unknown location policy, accelerator table kind, inline strings, ranges section suppression, section-as-reference mode, GNU macro format, `DW_OP_convert`, linkage-name policy, DWARF v5 address minimization, and key-instruction handling.
- `DwarfDebug::DwarfDebug` resolves debugger tuning (`GDB`/`LLDB`/`SCE`/`DBX`), DWARF version/format, split-DWARF mode, accel table kind, TLS opcode choice, string-offset table mode, entry-value emission, macro format, and address minimization.
- Variable location machinery centers on `DbgValueLoc`, `Loc::Single/MMI/EntryValue`, `DebugLocStream`, and `buildLocationList`.
- Call-site support is implemented by `collectCallSiteParameters`, `interpretValues`, and `constructCallSiteEntryDIEs`.
- Line-table behavior is driven by `beginInstruction`, `findPrologueEndLoc`, `computeKeyInstructions`, and `findForceIsStmtInstrs`.

Dependencies:
- Heavy coupling to `AsmPrinter`, `MCStreamer`, `DwarfCompileUnit`/`DwarfUnit`/`DwarfFile`, `LexicalScopes`, `DbgValueHistoryMap`, `DI*` metadata, and target hooks via `TargetInstrInfo`, `TargetRegisterInfo`, and `TargetLowering`.
- Uses `AddressPool`, `DIEHash`, `DWARFExpression` parsing, `MD5`, and `Triple`/object-format checks.

Integration role:
- `beginModule` seeds CUs, string/range/location table bases, and force-emitted retained types/enums.
- `beginFunctionImpl` initializes per-function line/debug state; `endFunctionImpl` collects entities, ranges, abstract scopes, call-site DIEs, and subprogram DIEs.
- `endModule` finalizes CU metadata and emits all DWARF sections in dependency order.

Risks:
- Extensive version- and consumer-specific branching; behavior differs materially across DWARF v2/v3/v4/v5, Mach-O/ELF/XCOFF/Wasm, and split vs non-split DWARF.
- Several paths intentionally drop debug info when unsupported or ambiguous: oversized loc entries, unhandled implicit-pointer loclists, missing scopes, multi-register complexity, conflicting fragment kinds.
- Call-site parameter interpretation assumes target `describeLoadedValue` quality and sometimes assumes compatible caller/callee calling conventions.
- Assertions encode layout invariants around delay slots, bundles, scope dominance, fragment ordering, and label placement.

Study notes:
- The file is best read in layers: constructor/config, CU lifecycle, function/entity collection, line-table logic, loclist/rnglist emission, macro emission, split-DWARF/type-unit paths, accelerator/pubnames emission.
- The densest logic is around location-list coalescing and `is_stmt` selection; both are correctness-sensitive and highly target/debugger dependent.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfDebug.h`
Purpose: public/internal declaration surface for DWARF debug emission state and helper data structures.

Important symbols/configuration:
- `DbgEntity` is the common base for `DbgVariable` and `DbgLabel`.
- `Loc` namespace defines location-state variants:
  - `Single`: one `DbgValueLoc`
  - `Multi`: index/tag into `DebugLocStream`
  - `MMI`: frame-index based locations from MachineModuleInfo side tables
  - `EntryValue`: register entry-value fragments
- `DbgVariable` stores one of those variants via `std::variant`, plus helpers like `getTag`, `isArtificial`, `isObjectPointer`.
- `DbgCallSiteParam`, `SymbolCU`, and `AccelTableKind` capture call-site params, arange ownership, and accel-table mode.
- `DwarfDebug` owns CU maps, concrete entities, loc streams, accel tables, address pool, split-DWARF holders, type-unit tracking, tuning flags, and per-function state.

Dependencies:
- Builds on `DebugHandlerBase`, `DwarfFile`, `DebugLocEntry`, `DebugLocStream`, `AddressPool`, `DbgEntityHistoryCalculator`, `MCDwarf`, and LLVM debug metadata classes.

Integration role:
- Declares the main hooks used by `AsmPrinter`: `beginModule`, `endModule`, `beginInstruction`, `beginCodeAlignment`, `beginFunctionImpl`, `endFunctionImpl`.
- Exposes target customization points: base-address reset, expression adjustment, target variable attributes, compile-unit range attachment, target-specific source-line recording.
- Provides accessors controlling downstream consumers such as compile units and expression emitters.

Risks:
- State surface is large and highly mutable; correctness depends on coordinated use of many booleans and caches.
- Variant-based variable storage is compact but makes invalid state combinations possible if callers misuse `emplace`/`holds`.
- Ownership/lifetime is subtle: `ConcreteEntities`, `ScopeVariables`, CU maps, and abstract entities are interdependent.

Study notes:
- Read this header as the data model for `DwarfDebug.cpp`: entity classes first, then `DwarfDebug` members, then lifecycle and emission APIs.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfException.h`
Purpose: declarations for exception-handling streamers that emit DWARF/CFI-related unwind metadata.

Important symbols/configuration:
- `DwarfCFIException` extends `EHStreamer` and tracks per-function flags for personality, LSDA, and CFI emission plus module-level `.cfi_section` emission and a list of seen personalities.
- `ARMException` is a separate `EHStreamer` specialization with ARM-specific typeinfo emission and target-streamer access.
- `AIXException` emits AIX compat unwind tables via `emitExceptionInfoTable`.

Dependencies:
- Depends on `EHStreamer`, `AsmPrinter`, `MCDwarf`, `MachineFunction`, `GlobalValue`, and `ARMTargetStreamer`.

Integration role:
- These classes sit alongside DWARF debug emission but target EH/unwind metadata rather than source-level debug info.
- The interfaces mirror the function/module lifecycle used by `AsmPrinter`.

Risks:
- Header only shows state and contracts; behavior depends on out-of-line implementations not shown here.
- Per-function booleans imply ordering sensitivity between `beginFunction`, basic-block section boundaries, and `endFunction`.

Study notes:
- Useful as a boundary marker: DWARF debug info and DWARF EH share the `AsmPrinter` lifecycle but are separate subsystems.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfExpression.cpp`
Purpose: lowers `DIExpression` plus machine locations into DWARF expression bytecode for both inline DIE locations and location lists.

Important symbols/configuration:
- Core emitters: `emitConstu`, `addReg`, `addBReg`, `addFBReg`, `addOpPiece`, `addStackValue`.
- Register lowering: `addMachineReg` maps machine regs to DWARF regs, super-register fragments, or subregister compositions.
- Expression fusion: `addMachineRegExpression` pattern-matches efficient encodings like `breg + offset`, handles fragments, entry values, and rejects unsupported multi-register/complex combinations.
- Type conversion: `DW_OP_LLVM_convert` becomes `DW_OP_convert` when allowed, else legacy sign/zero extension via `emitLegacySExt`/`emitLegacyZExt`.
- Special cases: FP constants, Wasm locations, implicit values, fragment offsets, extract-bits ops, `DW_OP_LLVM_implicit_pointer` rejection outside supported single-location paths.

Dependencies:
- Uses `DwarfCompileUnit`, `AsmPrinter`, `TargetRegisterInfo`, `DataLayout`, `DIExpressionCursor`, `APInt`/`APFloat`, and DWARF opcode enums.

Integration role:
- Shared lowering engine used by both `DebugLocDwarfExpression` and `DIEDwarfExpression`.
- Produces bytecode consumed by `DwarfDebug` loclist emission and DIE location attributes.

Risks:
- Many silent fallbacks to `Unknown`/`false`; unsupported expressions reduce debug fidelity rather than forcing hard failure.
- Multi-register composition is only partially supported and explicitly abandoned in some complex-expression paths.
- Legacy fallback behavior for pre-DWARF5 convert/stack-value cases is compatibility-driven, not semantically ideal.

Study notes:
- The key mental model is `LocationKind` + `LocationFlags`; most branches are preserving valid DWARF stack/location semantics while trying to compress encodings.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfExpression.h`
Purpose: abstraction for building DWARF expressions independent of whether output goes into a DIE or a `.debug_loc*` entry.

Important symbols/configuration:
- `DwarfExpression` holds common state: buffered register pieces, fragment offset tracking, pending subregister masks, location kind (`Unknown/Register/Memory/Implicit`), flags (`EntryValue`, `Indirect`, `CallSiteParamValue`), DWARF version, and optional `TagOffset`.
- Virtual emission interface separates encoding sink from lowering logic: `emitOp`, integer emitters, base-type refs, temporary-buffer controls, and `isFrameRegister`.
- Public lowering API includes `setLocation`, constant emitters, `addMachineRegExpression`, `beginEntryValueExpression`, `addExpression`, `addFragmentOffset`, and `addWasmLocation`.
- Two concrete emitters are declared:
  - `DebugLocDwarfExpression` for loclists via `BufferByteStreamer`
  - `DIEDwarfExpression` for single `DW_AT_location` via `DIELoc`

Dependencies:
- Depends on `ByteStreamer`, `DIExpression`, `MachineLocation`, `TargetRegisterInfo`, `AsmPrinter`, and `DwarfCompileUnit`.

Integration role:
- This header defines the interface boundary that lets `DwarfDebug` reuse one lowering engine for two output formats.

Risks:
- The API assumes strict call sequencing: set location, emit reg/expression pieces, then `finalize`.
- Bitfield-packed state (`LocationKind`, `SavedLocationKind`, `LocationFlags`, `DwarfVersion`) is compact but not self-validating.

Study notes:
- Read alongside `DwarfExpression.cpp`; the header gives the state machine, the `.cpp` gives the opcode-selection policy.

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfFile.cpp`
Purpose: container/emitter for DWARF units, abbreviation tables, string pools, scope variables/labels, and CU-owned range lists.

Important symbols/configuration:
- `DwarfFile` constructor initializes abbreviation storage and string pool.
- `emitUnits`/`emitUnit` switch to each unit’s section, emit headers and DIE trees, and skip directive-only or empty-abandoned units.
- `computeSizeAndOffsets` and `computeSizeAndOffsetsForUnit` assign CU-relative DIE offsets and accumulate section offsets; it fatal-errors if 32-bit DWARF overflows.
- `emitStrings` and `emitAbbrevs` flush pooled strings and abbrev tables.
- `addScopeVariable` partitions locals vs arguments by `DILocalVariable::getArg`.
- `addRange` interns CU range lists and reuses the most recent identical list for the same CU.

Dependencies:
- Works with `AsmPrinter`, `DwarfCompileUnit`/`DwarfUnit`, `LexicalScope`, `DbgVariable`, `DbgLabel`, `MCStreamer`, and the DWARF string/abbrev infrastructure hidden in `DwarfFile.h`.

Integration role:
- Acts as the backing store for `DwarfDebug`’s `InfoHolder` and `SkeletonHolder`.
- Bridges high-level CU construction with final section emission and offset computation.

Risks:
- `computeSizeAndOffsets` returns early on an empty abandoned CU in the loop; within this visible slice that looks like a potentially surprising control-flow choice because later CUs would be skipped.
- Range-list reuse only checks the last inserted list, so deduplication is local rather than global.

Study notes:
- This file is the emission backend for already-constructed DIE trees; most semantic decisions happen earlier in `DwarfDebug`, while this layer handles layout, pooling, and section writes.
