## `sources/llvm-project/llvm/include/llvm/IR/DIBuilder.h`
- Purpose: declares `llvm::DIBuilder`, the main construction API for LLVM IR debug metadata and debug intrinsics (`dbg.declare`, `dbg.value`, `dbg.assign`, labels, subprogram/type metadata).
- Important state: `Module &M`, `LLVMContext &VMContext`, single `DICompileUnit *CUNode`, tracking containers for enums, retained types, subprograms, globals, imports, macros, unresolved nodes, and per-subprogram preserved metadata via `SubprogramTrackedNodes`.
- Important symbols: `finalize()` and `finalizeSubprogram()` gate deferred metadata completion; `trackIfUnresolved`, `replaceTemporary`, `replaceVTableHolder`, and `replaceArrays` show this API manages temporary/cyclic metadata graphs explicitly.
- API shape: the header is a large factory surface for DWARF-facing metadata classes (`DIFile`, `DIType` variants, `DISubprogram`, `DILocalVariable`, `DIGlobalVariableExpression`, `DIModule`, lexical scopes, imports, macros, template params, array/vector/subrange metadata).
- Debug-intrinsic integration: `insertDeclare`, `insertDeclareValue`, `insertDbgValueIntrinsic`, `insertDbgAssign`, and `insertLabel` connect metadata objects to IR instructions/records; `DbgInstPtr` abstracts over `Instruction*` and `DbgRecord*`.
- Dependencies visible here: `DebugInfoMetadata.h`, `TrackingMDRef.h`, `BinaryFormat/Dwarf.h`, LLVM ADT containers, and forward-declared IR classes. This file is tightly coupled to LLVM metadata node classes and DWARF encodings.
- Integration role: frontends and IR generators use this builder to attach source-language structure to IR while preserving metadata reachability and delayed resolution across compile units and subprograms.
- Risks: many APIs are overloaded on raw integers vs `Metadata*`, which matters for dynamic sizes/offsets; failure to call `finalize()`/`finalizeSubprogram()` or misuse of temporary nodes can leave unresolved/cyclic metadata; comments note preservation semantics, so adding locals after subprogram finalization is invalid.
- Study notes: read this as three subsystems: metadata factories, debug intrinsic insertion, and lifecycle/cycle management. The unresolved-node tracking and `TrackingMDNodeRef` usage are the main clues to how LLVM keeps self-referential debug graphs safe.

## `sources/llvm-project/llvm/include/llvm/IR/DataLayout.h`
- Purpose: declares `llvm::DataLayout`, LLVM’s central ABI/layout model for sizes, alignments, pointer representations, mangling-related prefixes, and struct layout caching.
- Important symbols: `PrimitiveSpec` and `PointerSpec` store parsed layout rules; `PointerSpec` is especially important because it models fat/non-integral/unstable pointers, external state, address-space names, and null bit patterns.
- Parsing/configuration: layout is built from a target data-layout string; `DataLayout(StringRef)` aborts on malformed input, while `parse(StringRef)` returns `Expected<DataLayout>`. Private parsers split work across primitive, aggregate, pointer, and whole-layout specifiers.
- Key query surface: pointer sizes/alignment (`getPointerSize*`, `getIndexSize*`, `getPointerABIAlignment`, `getPointerPrefAlignment`), type sizes/alignment (`getTypeSizeInBits`, `getTypeAllocSize`, `getABITypeAlign`, `getPrefTypeAlign`), legal integer widths, address/index integer types, GEP offset helpers, and global preferred alignment.
- Non-integral-pointer model: `isNonIntegralAddressSpace`, `hasUnstableRepresentation`, `hasExternalState`, `mustNotIntroduceIntToPtr`, and `mustNotIntroducePtrToInt` expose constraints passes must respect for targets like CHERI-style or fat-pointer systems.
- Caching/integration: `LayoutMap` and `StructLayout` provide lazy struct-offset computation; `StructLayout` stores total size, alignment, padding flag, and per-element offsets using trailing objects.
- Inline implementation highlight: `getTypeSizeInBits(Type *Ty)` is defined here and dispatches on `TypeID`, including special handling for arrays, structs, scalable/fixed vectors, pointers by address space, and `TargetExtType` via `getLayoutType()`.
- Dependencies visible here: `Type`, `DerivedTypes`, `Alignment`, `TypeSize`, `TrailingObjects`, `APInt`, and error utilities. This file is foundational for IR analysis, codegen preparation, and any pass that reasons about memory layout.
- Risks: default-vs-explicit address-space behavior can hide bugs; pointer representation width may differ from address/index width; scalable-vector sizes require `TypeSize` rather than raw integers; using the string constructor on untrusted layout strings is unsafe because it aborts on parse failure.
- Study notes: separate “representation size” from “address/index size” when reading callers. The non-standard address-space APIs are the most semantically loaded part of the header.

## `sources/llvm-project/llvm/include/llvm/IR/DbgVariableFragmentInfo.h`
- Purpose: tiny helper struct describing a debug-variable fragment as `SizeInBits` plus `OffsetInBits`.
- Important symbols: `startInBits()`, `endInBits()`, and static `intersect(A, B)`.
- Behavior: `intersect` computes overlap without `<algorithm>`, returning `{0, 0}` for disjoint fragments and otherwise the overlapping size/offset.
- Dependencies: only `<cstdint>`; this is intentionally lightweight and header-only.
- Integration role: fragment math is shared infrastructure for partial-variable debug info, especially where variable pieces are tracked independently.
- Risks: zero-sized fragments are encoded as a valid struct value rather than an optional/error state, so callers must interpret `{0,0}` carefully.
- Study notes: this file is pure utility; its semantics matter because many higher-level debug APIs treat “whole variable” vs “fragment” differently.

## `sources/llvm-project/llvm/include/llvm/IR/DebugInfo.h`
- Purpose: declares higher-level debug-info utilities for querying, stripping, traversing, and transforming LLVM IR debug metadata, plus assignment-tracking support and a pass entry point.
- Important query helpers: `findDVRDeclares`, `findDVRValues`, `findDVRDeclareValues`, `findDbgUsers`, `findDbgValues`, `getDISubprogram`, and `getDebugValueLoc`.
- Mutation helpers: `StripDebugInfo`, `stripDebugInfo(Function&)`, `stripNonLineTableDebugInfo`, and `updateLoopMetadataDebugLocations` operate at module/function metadata cleanup or rewrite level.
- `DebugInfoFinder`: collects compile units, subprograms, global variable expressions, types, scopes, and macros reachable from a module/instruction. Internally it deduplicates via `NodesSeen` and walks compile units, scopes, imported entities, and macro trees.
- Assignment-tracking namespace `at`: exposes mappings between `DIAssignID`, `Instruction`, and `DbgVariableRecord`; supports deletion/RAUW/remapping, fragment-intersection calculation, and bulk tracking via `trackAssignments`.
- Important assignment types: `VarRecord` keys a variable by `DILocalVariable*` plus `DILocation*`; `StorageToVarsMap` maps `AllocaInst*` storage to tracked variables; `AssignmentInfo` models base alloca, bit offset, stored size, and whole-alloca detection using `DataLayout`.
- Pass integration: `AssignmentTrackingPass` is an `OptionalPassInfoMixin` with function- and module-level `run` entry points; `isAssignmentTrackingEnabled` checks the module flag that indicates the mode is active.
- Dependencies visible here: `DataLayout`, `IntrinsicInst`, `PassManager`, IR debug intrinsic classes, LLVM ADTs, and metadata nodes. This header bridges core IR utilities with newer assignment-tracking machinery.
- Risks: iterator invalidation is explicitly documented for `getAssignmentInsts`; assignment tracking depends on correct `DataLayout` size/offset reasoning; some comments note partial-variable handling is not fully generalized yet; stripping/downgrading debug info can intentionally discard type metadata.
- Study notes: this file splits cleanly into three layers: simple debug-record lookup, whole-module debug graph traversal/cleanup, and assignment tracking. The `at::calculateFragmentIntersect` and `AssignmentInfo` APIs are the key connection points to memory-layout reasoning.

## `sources/llvm-project/llvm/include/llvm/IR/DebugInfoFlags.def`
- Purpose: macro-definition file enumerating debug-info flag constants for `DINode::DIFlags` and `DISubprogram::DISPFlags`.
- Structure: requires caller-defined `HANDLE_DI_FLAG` and/or `HANDLE_DISP_FLAG`, then expands a single source of truth for flag names and bit values before undefining the macros.
- Important DI flags: visibility (`Private`, `Protected`, `Public`), structural/semantic markers (`FwdDecl`, `Virtual`, `Artificial`, `Prototyped`, `ObjectPointer`, `StaticMember`, `BitField`, `Thunk`, endianness flags, `AllCallsDescribed`, `NameIsSimplified`), and inheritance encodings packed into bits 16+.
- Important DISP flags: virtuality (`Virtual`, `PureVirtual`) plus subprogram properties like `LocalToUnit`, `Definition`, `Optimized`, `Pure`, `Recursive`, `MainSubprogram`, `Deleted`, and `ObjCDirect`.
- Special cases: `IndirectVirtualBase` is encoded as `Virtual | FwdDecl` rather than a unique bit; `Largest` helpers are conditionally emitted for bitmask-enum support and must track the highest defined bit.
- Dependencies/integration: this file is included by enum/bitmask declaration sites elsewhere; it is configuration data, not standalone code.
- Risks: bit-value collisions are intentional in places, so consumers must understand semantic composition; adding new flags requires updating the conditional `Largest` markers correctly.
- Study notes: treat this file as the canonical flag registry. When reading APIs in `DIBuilder.h` or metadata classes that accept `DINode::DIFlags`/`DISPFlags`, this is the meaning table.
