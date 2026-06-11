## `sources/llvm-project/clang/include/clang/AST/TypeBase.h`

Purpose: this is the core Clang AST type-system header. In the visible chunk it defines the storage model for `QualType` / `Type`, qualifier encoding, canonical-vs-sugared type behavior, and a large slice of the concrete type hierarchy used by parsing, Sema, diagnostics, serialization, and codegen-facing ABI logic.

Important symbols and configuration:
- `TypeAlignmentInBits = 4` / `TypeAlignment = 16`: low pointer bits are reserved for qualifier tagging. This is fundamental to `QualType`’s compact representation.
- `PointerAuthQualifier`: 32-bit packed representation for pointer authentication qualifiers, with strict bit-layout assertions and opaque serialization helpers.
- `Qualifiers`: 64-bit mask for CVR, `__unaligned`, ObjC GC/lifetime, address spaces, and pointer-auth. “Fast” qualifiers are the low 3 bits and can live directly in `QualType`; others require `ExtQuals`.
- `QualType`: smart-pointer wrapper over `Type*` / `ExtQuals*` plus fast qualifier bits. Key APIs split/desugar/canonicalize types and answer qualifier/property queries without forcing full desugaring.
- `ExtQualsTypeCommonBase`, `ExtQuals`: shared base/canonical storage and heap node for non-fast qualifiers.
- `Type`: root of the type hierarchy. It carries `TypeClass`, `TypeDependence`, linkage/cache bits, and a dense union of subclass-specific bitfields. The many `isX`, `getAsX`, `castAsX`, desugaring, and representation queries are the main semantic inspection surface.
- Function-type machinery is especially dense:
  - `FunctionType::ExtInfo`, `ExtParameterInfo`
  - `FunctionProtoType::ExtProtoInfo`, exception-spec storage, trailing-object layout
  - `FunctionEffect`, `FunctionEffectsRef`, `FunctionEffectSet`
- Template/deduction-related visible nodes include `TemplateTypeParmType`, `SubstTemplateTypeParmType`, `SubstPackType`, `DeducedType`, `AutoType`.
- Language/target-specific visible nodes include Objective-C lifetime/address-space handling, OpenCL image/opaque types, HLSL resource/SPIR-V types, SME attributes, WebAssembly refs, vector/matrix types, and bounds-safety sugar (`CountAttributedType`).

Dependencies:
- Heavy dependence on Clang AST and Basic headers: dependence flags, template names, address spaces, diagnostics, language options, calling conventions, source locations, visibility/linkage, pointer-auth options.
- Heavy LLVM ADT usage: `APInt`, `APSInt`, `ArrayRef`, `FoldingSet`, `PointerIntPair`, `PointerUnion`, `TrailingObjects`, `StringRef`, `Twine`.
- Integration with serialization is explicit via `AbstractTypeReader/Writer` friends and opaque-value helpers.
- Many APIs depend on `ASTContext`, `Decl` subclasses, `Expr`, `Stmt`, and printing policy, so this header is a central contract rather than an isolated type container.

Integration role:
- This file is the backbone of Clang’s type identity and sharing model: canonical types enable pointer-equality reasoning, while sugared nodes preserve user-written spelling for diagnostics and source fidelity.
- `FoldingSet` `Profile` methods across most nodes support uniquing in `ASTContext`.
- `TrailingObjects` are used to pack variable-sized type payloads efficiently, especially for function prototypes and some template/bounds constructs.
- The header exposes the predicates and representation details that downstream semantic checks, type printing, AST import/export, and ABI-sensitive codegen rely on.

Risks and sharp edges visible in this chunk:
- Layout-sensitive code is everywhere: low-bit tagging, packed masks, subclass bitfields, and `TrailingObjects`. Small changes can silently break AST uniquing, serialization compatibility, or pointer-tag assumptions.
- `Qualifiers::addQualifiers` / `removeQualifiers` mix boolean and enumerated qualifiers differently; callers must understand when equality vs superset logic is required.
- `QualType` local qualifier APIs intentionally differ from full qualifier queries; confusing “local” vs desugared/full qualifiers is an easy semantic bug source.
- Several comments call out non-obvious behavior:
  - `VariableArrayType` is intentionally not uniqued.
  - `MemberPointerType::Profile` avoids `getMostRecentCXXRecordDecl()` because of nondeterminism with external AST sources.
  - `_Atomic` is not stripped by `getUnqualifiedType()`.
  - function-type extra bits / exception-spec storage have ordering and presence invariants.
- This file mixes generic AST types with target/language extensions; consumers that assume “C-family type” means only C/C++ scalar/aggregate types will miss OpenCL/HLSL/ObjC-specific cases.

Study notes:
- Read this file in layers: `PointerAuthQualifier`/`Qualifiers` -> `QualType`/`ExtQuals` -> `Type` core bitfields -> concrete subclasses.
- Track three recurring concepts carefully: canonical type, sugar/desugaring, and dependence.
- For function types, study the trailing-object comment closely; it explains most of the storage complexity.
- For debugging semantic issues, `QualType::split()`, `getLocalQualifiers()`, `getCanonicalType()`, and `Type::getAs<T>()` are the key mental tools.
- For ABI/binary-tooling interest, the most relevant visible pieces are pointer-auth, calling convention / `ExtInfo`, parameter ABI metadata, exception-spec encoding, Arm SME attributes, and target-specific resource/reference/vector/matrix nodes.
