## `sources/llvm-project/llvm/include/llvm/IR/DebugInfoMetadata.h`
Purpose: this is the central declaration header for LLVM IR debug metadata nodes. It defines the class hierarchy rooted in `DINode`/`MDNode`, factory macros for `get`/`getDistinct`/`getTemporary`, and the typed metadata APIs used to model source files, scopes, types, variables, expressions, locations, macros, and compile units.

Important symbols/configuration:
- `DEFINE_MDNODE_GET*` macros standardize uniqued/distinct/temporary construction across metadata classes.
- `DISourceLanguageName` carries either plain language IDs or versioned language IDs.
- `DINode::DIFlags` and `DISubprogram::DISPFlags` encode many ABI/debug semantics into bitfields sourced from `DebugInfoFlags.def`.
- `EnableFSDiscriminator` and the `DILocation` discriminator helpers govern line-discriminator encoding, including interaction with pseudo probes.
- Major node families visible here:
  - structural/base: `DINode`, `GenericDINode`, `DIScope`, `DIType`, `DIVariable`, `DIExpression`
  - type system: `DIBasicType`, `DIFixedPointType`, `DIStringType`, `DIDerivedType`, `DISubrangeType`, `DICompositeType`, `DISubroutineType`
  - scope/program: `DIFile`, `DICompileUnit`, `DILocalScope`, `DISubprogram`, `DILexicalBlock`, `DILexicalBlockFile`, `DINamespace`, `DIModule`
  - source entities: `DILocalVariable`, `DIGlobalVariable`, `DILabel`, `DIObjCProperty`, `DIImportedEntity`
  - debug-value helpers: `DIAssignID`, `DIArgList`, `DebugVariable`, `DebugVariableAggregate`
- Many classes pack state into `SubclassData1/16/32` and fixed operand slots; `N_OPERANDS` / `MY_FIRST_OPERAND` constants document those layouts.

Dependencies:
- Core IR metadata/value types: `Metadata.h`, `Constants.h`, `ConstantAsMetadata`, `MDString`, `MDTuple`, `ValueAsMetadata`.
- Debug-specific helpers: `DbgVariableFragmentInfo.h`, `PseudoProbe.h`, `Discriminator.h`.
- LLVM ADTs heavily shape the API: `ArrayRef`, `PointerUnion`, `SmallVector`, `iterator_range`, `DenseMapInfo`, `optional`.

Integration role:
- This header is the typed API layer between frontends/transforms and downstream debug consumers such as the verifier, bitcode reader/writer, DWARF emission, pseudo-probe profiling, and variable-location tracking.
- The newer assignment/value tracking path is already reflected via `DIAssignID`, `DIArgList`, and `DebugVariable`, so this file bridges classic metadata nodes with newer debug-record machinery.

Risks:
- Operand indexing is manual and pervasive; changing layout is high-risk because accessors assume exact operand numbers.
- Mutation is only valid for `distinct` nodes in specific cases; misuse can break uniquing or trigger RAUW behavior.
- `DILocation` discriminator logic is subtle: FS discriminators, pseudo-probe discriminators, duplication factors, and copy identifiers all share one encoded field.
- `DIExpression` is effectively a bytecode container; invalid operator sequences or incorrect variadic/non-variadic handling will surface late.
- ODR uniquing for `DICompositeType` and retained-node cleanup in `DISubprogram` show that cross-module merging is a known sharp edge.

Study notes:
- Read this header by hierarchy, not linearly: `DINode` -> scopes/types/variables -> `DILocation`/`DIExpression`.
- Pay attention to which classes are uniqued versus intentionally distinct-only (`DIAssignID`, `DICompileUnit`).
- For transforms, the most operationally important pieces are `DISubprogram`, `DILocation`, `DILocalVariable`, `DIExpression`, and fragment/discriminator helpers.

## `sources/llvm-project/llvm/include/llvm/IR/DebugLoc.h`
Purpose: `DebugLoc` is a lightweight, tracking wrapper around `DILocation` for use on instructions and APIs that should not depend directly on full debug metadata internals.

Important symbols/configuration:
- `DebugLoc` exposes pointer-like access to `DILocation` while remaining nullable and cheap to copy.
- In coverage-tracking builds, `DebugLocTrackingRef` becomes `DILocAndCoverageTracking` instead of plain `TrackingMDNodeRef`.
- `DebugLocKind` annotates intentionally-empty locations: `Normal`, `CompilerGenerated`, `Dropped`, `Unknown`, `Temporary`.
- Optional origin tracking (`LLVM_ENABLE_DEBUGLOC_TRACKING_ORIGIN`) records stack traces in `DbgLocOrigin` for diagnosing where empty/unexpected locations came from.
- Core helpers:
  - `getMergedLocation` / `getMergedLocations`
  - `orElse`
  - `appendInlinedAt`
  - `replaceInlinedAtSubprogram`
  - `getFnDebugLoc`
  - `isSameSourceLocation`

Dependencies:
- `TrackingMDRef.h` provides RAUW-safe metadata tracking.
- Forward declarations keep this header light; it depends on `DILocation` behavior without pulling in `DebugInfoMetadata.h`.

Integration role:
- This is the instruction-facing debug location API. Passes and IR builders can attach, merge, preserve, or intentionally drop locations without manipulating `DILocation` storage directly.
- The conditional coverage/origin machinery makes the same API serve both production builds and debugify-style diagnostics.

Risks:
- Constructing from arbitrary `MDNode*` is allowed for textual IR forward references, but later access assumes it resolves to `DILocation`.
- Semantics differ by build configuration: annotated empty locations exist only when tracking coverage is enabled.
- `orElse` is not a trivial null-coalescing helper in coverage builds; it preserves annotation semantics.

Study notes:
- Treat `DebugLoc` as the public instruction API and `DILocation` as the metadata implementation detail.
- If researching location propagation bugs, focus on merge behavior, inline-chain rebuilding, and the annotated-empty-location states.

## `sources/llvm-project/llvm/include/llvm/IR/DebugProgramInstruction.h`
Purpose: this header declares the non-intrinsic “debug record” representation for variable/label program positions. Instead of encoding debug events as `llvm.dbg.*` instructions, it stores them as `DbgRecord`s attached to per-instruction `DbgMarker`s.

Important symbols/configuration:
- `DbgRecordParamRef<T>` is a typed `TrackingMDNodeRef` wrapper designed to avoid including the large metadata header.
- `DbgRecord` is the polymorphism-without-vtable base. It stores `DebugLoc`, a `Kind`, and list-node linkage, and dispatches manually via `RecordKind`.
- `DbgLabelRecord` models `llvm.dbg.label`.
- `DbgVariableRecord` models variable records and is the heavy-weight type here.
  - `LocationType`: `Declare`, `Value`, `Assign`, `DeclareValue`
  - tracks variable/expression/address-expression metadata
  - supports both single-location and `DIArgList` multi-location forms
  - supports assign-specific fields: `DIAssignID`, address component, kill-address/location helpers
- `DbgMarker` owns the ordered `simple_ilist<DbgRecord>` for a single instruction position and provides move/clone/absorb/drop operations.
- `filterDbgVars` is a convenience adaptor over mixed `DbgRecord` lists.

Dependencies:
- Core IR containers and utilities: `ilist`, `Instruction`, `BasicBlock`, `SymbolTableListTraits`.
- Debug interfaces: `DebugLoc.h`, `DbgVariableFragmentInfo.h`, `DebugValueUser`-style behavior via inheritance in `DbgVariableRecord`.
- This file deliberately forward-declares most metadata classes to keep compile-time cost down.

Integration role:
- It is the bridge between classic intrinsic-based debug info and the newer marker/record representation.
- `DbgVariableRecord::createDebugIntrinsic` and `DbgRecord::createDebugIntrinsic` explicitly support round-tripping back to `llvm.dbg.*` intrinsics.
- `DbgMarker` gives instructions a separate ordered debug-event stream, which preserves debug record order even when instructions move or disappear.

Risks:
- The design depends on stable ordering of records around instructions; APIs like `InsertAtHead`, ranged absorption, and marker removal reflect that ordering sensitivity.
- Base-class manual dispatch means every new `DbgRecord` subclass must update all switch-like methods; omissions are easy and dangerous.
- Parsing constructors allow unresolved `MDNode*` placeholders; premature access can crash.
- `DbgVariableRecord` has several state modes (`dbg.value`, `dbg.declare`, `dbg.assign`, arg-list forms), so invalid field combinations are an easy source of bugs.

Study notes:
- The mental model is “debug records at positions” rather than “debug intrinsics as instructions”.
- For understanding current migration work, focus on `DbgMarker`, `DbgRecord`, and `DbgVariableRecord` creation/round-trip methods.
- The header comment is important: it explains why position storage and value storage were split and why ordering semantics still leak through the API.
