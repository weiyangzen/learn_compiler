## `sources/llvm-project/clang/lib/AST/ASTImporterLookupTable.cpp`
- Purpose: builds and maintains an `ASTImporterLookupTable` that maps `(DeclContext, DeclarationName)` to candidate `NamedDecl`s for fast importer-side lookup.
- Important symbols: anonymous `Builder : RecursiveASTVisitor<Builder>`, `add/remove/update/updateForced/lookup/contains`, and special `VisitFriendDecl` / `VisitTypedefNameDecl` hooks that add non-obvious reachable declarations.
- Dependencies/integration: traverses a `TranslationUnitDecl`, indexes normal `NamedDecl`s, record decls reached through typedefs, record fields, and special-cases `va_list` plus enclosing `std` namespace visibility for import.
- Risks/study notes: friend-type handling is intentionally selective and treats typedef/using friends as unindexable because importer does not organize typedef redecl chains; `add(NamedDecl*)` duplicates entries into both `getDeclContext()` and `getRedeclContext()`, so callers moving declarations must use `update`; `dump(DeclContext*)` prints `"empty"` when missing but still dereferences `DCI->second`, which is a visible debug-path bug.

## `sources/llvm-project/clang/lib/AST/ASTStructuralEquivalence.cpp`
- Purpose: implements structural equivalence for Clang AST nodes, especially for AST import and ODR checking, using a queued graph walk over declaration pairs rather than recursive re-entry into public APIs.
- Important symbols: overloaded `IsStructurallyEquivalent(...)` helpers for `QualType`, `Decl`, `Stmt`, template constructs, records/enums/templates/ObjC nodes; `StmtComparer`; attribute comparison via `areDeclAttrsEquivalent`; and `StructuralEquivalenceContext::{IsEquivalent, checkDeclQueue, Finish}`.
- Dependencies/configuration: heavily depends on AST node classes, diagnostics, `LangOpts` (`C23`, `StrictTypeSpelling`, `IgnoreTemplateParmDepth`), and `StructuralEquivalenceKind::Minimal`; diagnostics are routed through `Diag1/Diag2` and downgraded via `getApplicableDiagnostic`.
- Integration role: central equivalence engine used by importer-style cross-AST matching, record/enum ODR checks, template parameter matching, and attribute-aware compatibility checks; it canonicalizes types unless strict spelling is requested and queues decl comparisons to avoid infinite revisits.
- Risks/study notes: comments at top are operationally important, because static helpers must not call the public `IsEquivalent` members or they corrupt `DeclsToCheck`/`VisitedDecls`; behavior changes materially in C23 mode (enum underlying types, record context rules, enum order, attribute checking); visible suspicious logic includes `TemplateName::AssumedTemplate` initializing both `TN1` and `TN2` from `N1`, and `Type::PackIndexing` where missing braces make pattern mismatch only fail if the index expression also mismatches.

## `sources/llvm-project/clang/lib/AST/ASTTypeTraits.cpp`
- Purpose: provides runtime AST node kind metadata (`ASTNodeKind`) and a dynamically typed container (`DynTypedNode`) used to hold/inspect heterogeneous AST nodes safely.
- Important symbols: generated `ASTNodeKind::AllKindInfo`, `isBaseOf`, `getCladeKind`, `getMostDerivedType`, `getMostDerivedCommonAncestor`, `getFromNode(...)` overloads, and `DynTypedNode::{print,dump,getSourceRange}`.
- Dependencies/integration: relies on generated `.inc/.def` node lists for decls/stmts/types/typelocs/OpenMP clauses/attrs, so this file is the bridge from compile-time AST class hierarchies to runtime matching and traversal utilities.
- Risks/study notes: kind tables must stay synchronized with generated node lists; unsupported node payloads degrade to `"Unable to print/dump..."`; `getSourceRange(bool IncludeQualifier)` has bespoke qualifier-stripping for several `TypeLoc` subclasses, which is important for tooling that wants the unqualified type spelling.

## `sources/llvm-project/clang/lib/AST/AttrDocTable.cpp`
- Purpose: exposes `Attr::getDocumentation()` by indexing a generated table of per-attribute documentation strings.
- Important symbols: generated `AttrDocTable.inc`, `AttrDoc[]`, and `clang::Attr::getDocumentation(clang::attr::Kind K)`.
- Dependencies/integration: driven by `clang/Basic/AttrList.inc`, so attribute enumeration order must match the generated documentation array.
- Risks/study notes: behavior is intentionally minimal; out-of-range kinds return `""`, so bad enum/table skew would silently degrade documentation lookup.

## `sources/llvm-project/clang/lib/AST/AttrImpl.cpp`
- Purpose: contains out-of-line attribute helpers for pretty-printing pragmas/attributes, computing attribute semantics, and comparing attribute payloads for structural equivalence.
- Important symbols: `LoopHintAttr::{printPrettyPragma,getValueString,getDiagnosticName}`, `OMPDeclareSimdDeclAttr::printPrettyPragma`, `OMPDeclareTargetDeclAttr::{getActiveAttr,isDeclareTargetDeclaration,getDeviceType,getLocation}`, `OMPDeclareVariantAttr::printPrettyPragma`, `AlignedAttr::getAlignment`, `FormatMatchesAttr::getFormatString`, and `equalAttrArgs` specializations plus generated `AttrImpl.inc`.
- Dependencies/integration: ties attributes into `ASTStructuralEquivalence`, AST printing policy, OpenMP clause naming helpers, constant-expression evaluation, and generated per-attribute implementations from `AttrImpl.inc`.
- Risks/study notes: attribute equivalence is type-driven and intentionally incomplete for some argument categories called out in comments (`DeclArgument`, `OMPTraitInfoArgument`, variadic interop info), so unsupported payload kinds compare unequal unless a specialization exists; `OMPDeclareTargetDeclAttr::getActiveAttr` resolves redecl conflicts by highest `Level`, which is an important precedence rule.

## `sources/llvm-project/clang/lib/AST/Availability.cpp`
- Purpose: computes merged symbol availability information across redeclarations and containing declaration contexts.
- Important symbols: internal `AvailabilitySet`, `createInfoForDecl`, `AvailabilityInfo::mergeWith`, and `AvailabilityInfo::createFromDecl`.
- Dependencies/integration: consumes `AvailabilityAttr`, `UnavailableAttr`, `DeprecatedAttr`, `Decl::redecls()`, enclosing `DeclContext`s, and target platform name from `ASTContext::getTargetInfo()`.
- Integration role: lets semantic consumers ask “what is the effective availability of this declaration on the current target platform?” while also propagating unconditional deprecated/unavailable state from any redeclaration or enclosing context.
- Risks/study notes: per-platform data is accumulated internally but `createFromDecl` only returns the entry for the current target platform; merge semantics are asymmetric by field (`Introduced` takes max, `Deprecated/Obsoleted` prefer smallest non-empty version), so version conflicts collapse by policy rather than retaining provenance.

## `sources/llvm-project/clang/lib/AST/ByteCode/BitcastBuffer.cpp`
- Purpose: implements bit-level storage/copying for the constexpr interpreter’s bytecode subsystem, with explicit target-endianness handling and initialized-bit tracking.
- Important symbols: local `bitof`, `BitcastBuffer::{pushData,copyBits,allInitialized,markInitialized,rangeInitialized}`.
- Dependencies/integration: works with `Bits`, `BitRange`, `Endian`, `llvm::upper_bound`, and the `BitcastBuffer` layout defined in the header; used when interpreter values need bitwise reinterpretation instead of typed loads/stores.
- Risks/study notes: `pushData`/`copyBits` compute different destination/source bit positions for little vs big endian, so callers must pass offsets in the file’s bit-index convention; initialization tracking is range-based and linear-time; `markInitialized` partially merges only the common append case and otherwise assumes inserted ranges stay sorted/non-overlapping, enforced only under `NDEBUG`.

## `sources/llvm-project/clang/lib/AST/ByteCode/BitcastBuffer.h`
- Purpose: declares the interpreter-side bit/byte utility types and the `BitcastBuffer` container used for endianness-aware bit copies and initialization tracking.
- Important symbols/configuration: `enum class Endian`, `Bits`, `Bytes`, `BitRange`, and `BitcastBuffer` with `FinalBitSize`, raw `Data`, `InitializedBits`, `pushData`, `copyBits`, `markInitialized`, `rangeInitialized`, and templated `deref`.
- Dependencies/integration: lightweight utility header using `llvm::SmallVector`, `std::byte`, and `unique_ptr`; it forms the ABI of the bitcast support used by the bytecode interpreter.
- Risks/study notes: `Bits::roundToBytes()` is truncating, so many paths assert full-byte widths before converting; `BitRange::contains` is non-const; `deref<T>` reinterprets the underlying storage directly, so correctness depends on buffer alignment/layout and the caller honoring target representation assumptions.

## `sources/llvm-project/clang/lib/AST/ByteCode/Boolean.h`
- Purpose: defines the interpreter’s `Boolean` value type with conversion, comparison, APValue/APSInt bridging, bitcast I/O, and primitive operations.
- Important symbols: `Boolean::toAPSInt/toAPValue`, `bitcastFromMemory/bitcastToMemory`, arithmetic/logical helpers (`add`, `sub`, `mul`, `inv`, `neg`), and interpreter traits such as `bitWidth`, `isSigned`, `min/max`, `inRange`.
- Dependencies/integration: plugs into the bytecode VM’s generic numeric interface alongside `Integral` types and Clang constant-evaluation data structures (`APValue`, comparison categories).
- Risks/study notes: operators model interpreter semantics, not ordinary arithmetic types: `add` is logical OR, `mul` is logical AND, `sub` is XOR, unary `-`/`neg` are no-ops, and `operator~` always returns `true`; `decrement` is intentionally unreachable, so generic arithmetic code must avoid treating `Boolean` like a decrementable integer.

## `sources/llvm-project/clang/lib/AST/ByteCode/ByteCodeEmitter.cpp`
- Purpose: implements bytecode emission/linking for the interpreter, turning analyzed functions into serialized opcodes, relocations, scope metadata, and source maps.
- Important symbols: `ByteCodeEmitter::compileFunc`, `createLocal`, label machinery (`emitLabel`, `getOffset`), generic `emit`/`emitSerialized`, `emitOp`, jump helpers, `speculate`, and generated opcode emitters from `Opcodes.inc`.
- Dependencies/integration: depends on `Context`, `Program`, `Function`, record layout support, lambda capture metadata, `PrimType` classification, and serializable runtime values like `Floating`, `IntegralAP`, and `FixedPoint`.
- Integration role: `compileFunc` is the handoff from AST `FunctionDecl` to interpreter `Function` bytecode, including parameter indexing, lambda capture offsets, validity flags, source mapping, and final code attachment.
- Risks/study notes: only constexpr/MS constexpr functions and lambda static invokers are eligible for full compilation; pointer operands are marshalled as 32-bit native-pointer IDs via `Program`, and jump targets are patched as signed 32-bit offsets, so code size is capped to `unsigned`; if compilation is ineligible or `visitFunc` fails, the function is still marked fully compiled, which callers must interpret carefully.

## `sources/llvm-project/clang/lib/AST/ByteCode/ByteCodeEmitter.h`
- Purpose: declares the abstract bytecode emitter interface and shared state used by concrete AST-to-bytecode compilers.
- Important symbols: `ByteCodeEmitter`, `compileFunc`, label/jump helpers, speculative execution helper, local allocation callback `createLocal`, virtual AST visitation hooks (`visitFunc`, `visitExpr`, `visitLValueExpr`, `visitDeclAndReturn`, `visit`, `emitBool`), and generated opcode prototypes from `Opcodes.inc`.
- Dependencies/integration: owns mutable emission state (`Params`, `LambdaCaptures`, `Descriptors`, `LocOverride`, `Code`, `SrcMap`, relocation tables) and references the active `Context` and `Program`.
- Risks/study notes: `compileFunc` has a default `Function *Func = nullptr` in the declaration but the implementation asserts `Func`, so the API shape is looser than the actual contract; stateful members imply one emitter instance is tied to a single ongoing function compilation at a time.

## `sources/llvm-project/clang/lib/AST/ByteCode/Char.h`
- Purpose: defines the interpreter’s 8-bit `Char<Signed>` numeric wrapper, including conversions, overflow-aware arithmetic hooks, bit operations, shifting, and APValue/APSInt bridging.
- Important symbols: `CharRepr`, `Char<Signed>`, conversion helpers (`from`, `toAPSInt`, `toAPInt`, `toAPValue`, `toUnsigned`), arithmetic/bitwise helpers (`add/sub/mul/div/rem/bitAnd/bitOr/bitXor/neg/comp`), `truncate`, `countLeadingZeros`, and `bitcastToMemory/bitcastFromMemory`.
- Dependencies/integration: sits in the interpreter numeric tower beside `Integral`; relies on `Integral.h` UB helpers like `CheckAddUB`/`CheckSubUB`/`CheckMulUB`, LLVM integer utilities, and Clang diagnostic/value classes.
- Risks/study notes: the type is fixed at 8 bits regardless of target `char` width; `truncate` performs sign-extension manually for signed chars; shifts do not do explicit UB/range checks here; `countLeadingZeros()` is valid only for unsigned or non-negative signed values, with negative signed inputs marked unreachable.
