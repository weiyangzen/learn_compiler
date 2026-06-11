## `sources/llvm-project/clang/lib/AST/MicrosoftMangle.cpp`
Purpose: implements Clang’s Microsoft Visual C++ ABI name mangling for declarations, types, RTTI artifacts, thunks, string literals, and various ABI-only helper symbols. It is the core AST-side encoder used when targeting the MS ABI.

Important symbols/configuration:
- `MicrosoftMangleContextImpl` extends `MicrosoftMangleContext` and owns numbering/state for discriminators, lambdas, SEH blocks, anonymous namespace hashing, and public entrypoints like `mangleCXXName`, `mangleThunk`, `mangleCXXVFTable`, `mangleStringLiteral`.
- `MicrosoftCXXNameMangler` performs per-symbol encoding. Key state includes name/type backreference tables, template-arg memoization, `Structor`/`StructorType` for ctor/dtor variants, and `PointersAre64Bit`.
- `msvc_hashing_ostream` enforces MSVC-like long-name handling: names under 4096 bytes pass through; longer names are replaced with `??@<md5>@`, preserving leading `\01`.
- ABI behavior is gated by language/target settings from `ASTContext` / `LangOptions`, especially `isCompatibleWithMSVC(...)`, pointer width, ObjC mode, C++17 noexcept mangling, HLSL, address spaces, `RegCall4`, CUDA/OpenCL kernel attrs.

Dependencies:
- Heavy AST coupling: `Decl`, `Type`, `TemplateArgument`, `APValue`, `GlobalDecl`, `VTableBuilder`, `CXXInheritance`, `ASTRecordLayout`.
- Uses `MicrosoftVTableContext` for virtual member pointer thunk location data.
- Uses diagnostics (`diag::err_ms_mangle_unsupported*`) instead of silently inventing manglings for many unsupported dependent/extension cases.
- Uses LLVM support utilities: `MD5`, `JamCRC`, `xxh3_64bits`, `StringSaver`, `APSInt`, `APFloat`.

Integration role:
- Called by CodeGen / ABI lowering whenever a symbol name, RTTI name, vf/vbtable symbol, guard variable, SEH helper, or string literal name must match MS ABI rules.
- Encodes many Clang-only extensions into artificial `__clang`/synthetic tag types so they remain linkable even when MSVC has no native encoding.
- Handles subtle source-sensitive mangling decisions: first declaration vs canonical type, default-argument lambdas, block literals, extern `"C"` overloadability, anonymous namespaces, and template NTTP structural values.

Risks:
- Behavior is intentionally non-canonical in many places because MSVC mangles “as written”; refactors that canonicalize more aggressively can silently break ABI compatibility.
- Many unsupported type/value forms only emit diagnostics (`decltype`, dependent vectors/matrices, some template expressions, fixed-point/matrix APValues); these are extension pressure points.
- Template structural value mangling contains compatibility quirks and admitted collision risk, especially array-to-pointer decay and MSVC bug emulation.
- Long-name hashing and anonymous-namespace hashing are Clang-defined, not MSVC-derived; compatibility is intentionally internal-only there.

Study notes:
- Start from `mangleCXXName` -> `MicrosoftCXXNameMangler::mangle` -> `mangleName` / `mangleFunctionEncoding` / `mangleVariableEncoding`.
- `mangleType` plus the overload set is the main dispatch tree; `QualifierMangleMode` controls whether qualifiers are emitted, escaped, or treated as result-type syntax.
- Template argument support is extensive and worth reading separately: `mangleTemplateArg` and `mangleTemplateArgValue`.
- ABI-special symbol builders near the end of the file are a good map of non-user-facing MS ABI artifacts: thunks, RTTI, catchable types, guard vars, init/fini stubs, string literals.

## `sources/llvm-project/clang/lib/AST/NSAPI.cpp`
Purpose: provides a cached AST utility for recognizing and constructing Objective-C Foundation / Cocoa identifiers and selectors used by semantic analysis, literal lowering, and diagnostics.

Important symbols/configuration:
- `NSAPI` stores lazily initialized `IdentifierInfo*` and `Selector` caches tied to one `ASTContext`.
- Selector families are grouped by enum kinds: `NSStringMethodKind`, `NSArrayMethodKind`, `NSDictionaryMethodKind`, `NSSetMethodKind`, `NSNumberLiteralMethodKind`.
- `getNSNumberFactoryMethodKind(QualType)` maps builtin / typedef’d scalar types to the correct `NSNumber` factory or initializer selector kind, with special handling for ObjC typedefs `BOOL`, `NSInteger`, `NSUInteger`.
- ObjC-only helpers include `isObjCBOOLType`, `isObjCNSIntegerType`, `isObjCNSUIntegerType`, `isObjCEnumerator`, `isSubclassOfNSClass`, `GetNSIntegralKind`.

Dependencies:
- Uses `ASTContext` identifier and selector tables as the canonical interning mechanism.
- Depends on ObjC AST nodes (`ObjCInterfaceDecl`, selectors, `DeclRefExpr`, `EnumConstantDecl`) and Clang type nodes (`BuiltinType`, `TypedefType`).
- `llvm::StringSwitch` is used for typedef-name classification in `GetNSIntegralKind`.

Integration role:
- Centralizes hard-coded Foundation knowledge so ObjC semantic checks can ask semantic questions without duplicating selector spelling logic.
- Supports recognition of collection subscripting/mutation selectors, NSString constructors, NSNumber literal construction, and typedef-based integral-family classification.
- Because it interns everything through `ASTContext`, repeated queries are cheap after first use.

Risks:
- Coverage is intentionally enumerated and therefore brittle: newly relevant Foundation APIs or selector spellings require manual extension.
- `isMacroDefined` only checks identifier macro presence and explicitly ignores module visibility nuances.
- `GetNSIntegralKind` relies on typedef spelling, not deeper semantic equivalence; equivalent user typedef chains only match if they preserve the expected names.
- `get*MethodKind(Selector)` performs linear scans over small enum spaces; fine today, but it is table-driven rather than generated.

Study notes:
- Read `getNSClassId`, then the selector constructors, then the reverse lookup helpers (`getNSArrayMethodKind`, etc.).
- The `NSNumber` mapping logic is the densest semantic part; it shows how ObjC typedef recognition layers on top of builtin-type dispatch.
- This file is pure AST/semantic utility: no parsing, no CodeGen, no runtime queries.

## `sources/llvm-project/clang/lib/AST/NestedNameSpecifier.cpp`
Purpose: implements storage, printing, dependence classification, and source-location building for C++ `NestedNameSpecifier` / `NestedNameSpecifierLoc` representations such as `::`, `ns::`, `T::`, and `__super::`.

Important symbols/configuration:
- `NestedNameSpecifier::MakeNamespaceAndPrefixStorage` interns namespace+prefix pairs in `ASTContext` using a `FoldingSet`, ensuring structural sharing.
- `NestedNameSpecifier::isFullyQualified` and `getDependence` are core semantic queries; dependence propagates through type prefixes and treats `__super` as dependent when its record context is dependent.
- `print` renders the specifier with policy-sensitive type printing and optional trailing `::`.
- `NestedNameSpecifierLocBuilder` owns the transient serialized source-location payload for building `NestedNameSpecifierLoc`. It supports `Make`, `Extend`, `MakeGlobal`, `MakeMicrosoftSuper`, `PushTrivial`, `Adopt`, `getWithLocInContext`.

Dependencies:
- Tied to `ASTContext` allocation and interning facilities.
- Uses `TypeLoc` opaque data for type-specifier location storage.
- Relies on `PrintingPolicy`, `LangOptions`, `SourceLocation`, and `Decl`/`DeclCXX` abstractions.

Integration role:
- Provides the canonical AST representation for qualified lookup prefixes used throughout parsing, semantic analysis, pretty-printing, and AST serialization-like in-memory storage.
- `NestedNameSpecifierLocBuilder` bridges semantic qualifiers and exact source spelling, allowing downstream consumers to preserve token locations for diagnostics, rewriting, and tooling.

Risks:
- The location builder manually manages raw byte buffers with ownership encoded via `BufferCapacity == 0`; this is efficient but subtle and easy to misuse if invariants change.
- `PushTrivial` synthesizes “bogus but well-formed” locations for reconstructed qualifiers; consumers must not treat them as faithful source spellings.
- Buffer serialization stores raw pointers (`TypeLoc` opaque data, AST-context-owned memory assumptions), so lifetime assumptions are tightly coupled to `ASTContext`.

Study notes:
- The semantic half is small: `isFullyQualified`, `getDependence`, `print`.
- The rest of the file is mostly about compact location-data construction and ownership transfer; track `Buffer`, `BufferSize`, and `BufferCapacity` carefully.
- `Adopt` vs `getWithLocInContext` is the key distinction: borrowed ASTContext memory versus copied temporary storage.
