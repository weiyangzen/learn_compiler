## `sources/llvm-project/clang/lib/Sema/SemaOverload.cpp`

Partial chunk covering the opening and a large portion of Clang’s overload-resolution and implicit-conversion implementation in `Sema`.

**Purpose:** Implements semantic analysis support for C++ overload resolution, including standard/user-defined conversion sequence construction, ranking, diagnostics, function redeclaration overload checks, reference binding, object argument initialization, Objective-C/CUDA/HLSL/OpenCL/vector/matrix-specific conversion behavior, and template deduction failure reporting.

**Important symbols and logic:**

- `CreateFunctionRefExpr` builds a `DeclRefExpr` for an overloaded function resolution result, diagnoses use, marks references, resolves exception specs, then applies function-to-pointer decay.
- `GetConversionRank`, `GetDimensionConversionRank`, and `GetImplicitConversionName` map `ImplicitConversionKind` values to ranking/debug names, including HLSL vector/matrix-specific ranks.
- `StandardConversionSequence::setAsIdentityConversion`, `getRank`, `getNarrowingKind`, and `dump` define core representation, ranking, narrowing detection, and debug output for standard conversions.
- `TryImplicitConversion`, `TryUserDefinedConversion`, `TryCopyInitialization`, `TryListConversion`, and `TryReferenceInit` are the main conversion-sequence constructors used during overload resolution.
- `IsStandardConversion` is the central standard conversion classifier. It handles lvalue-to-rvalue, array/function decay, promotions, pointer/member pointer conversions, boolean conversions, vector/matrix conversions, C-only compatible conversions, transparent unions, atomics, overflow behavior types, OpenCL event/queue/sampler constants, fixed-point conversions, function pointer conversions, and qualification conversions.
- `IsUserDefinedConversion` enumerates constructors and conversion functions, builds an `OverloadCandidateSet`, chooses the best viable candidate, and records the selected constructor/conversion function plus before/after standard conversions.
- `CompareImplicitConversionSequences`, `CompareStandardConversionSequences`, `CompareQualificationConversions`, `CompareDerivedToBaseConversions`, and `CompareOverflowBehaviorConversions` implement overload ranking rules.
- `Sema::CheckOverload`, `Sema::IsOverload`, and `Sema::IsOverride` compare function declarations for overload/redeclaration/override identity, including function templates, constraints, explicit object parameters, CUDA attributes, `pass_object_size`, `enable_if`, ref qualifiers, and using-declaration hiding rules.
- `MakeDeductionFailureInfo` and `DeductionFailureInfo::*` convert template deduction failures into overload-candidate diagnostic storage.
- `OperatorRewriteInfo::allowsReversed` / `shouldAddReversed` support C++20 rewritten candidates for `==` and `<=>`, including suppression when a corresponding `!=` exists.
- `Sema::IsFunctionConversion` permits conversions dropping `noreturn`, `noexcept`, CFI unchecked callee state, compatible ext-parameter-info, and function effects when the adjusted canonical type matches.
- `Sema::IsPointerConversion`, `isObjCPointerConversion`, `IsBlockPointerConversion`, `IsMemberPointerConversion`, and related `Check*Conversion` functions encode pointer, Objective-C pointer, block pointer, and member-pointer conversion validity and diagnostics.
- `Sema::CompareReferenceRelationship` and `FindConversionForRefInit` implement reference compatibility and conversion-function lookup for reference initialization.
- `TryObjectArgumentInitialization` and visible start of `PerformImplicitObjectArgumentInitialization` handle implicit/explicit object parameters for member function calls.

**Dependencies:** This file depends heavily on Clang AST and Sema infrastructure: `ASTContext`, `QualType`, `Expr`, `Decl`, `CXXRecordDecl`, `FunctionDecl`, `FunctionProtoType`, `OverloadCandidateSet`, `Initialization`, `Lookup`, template deduction, diagnostics, Objective-C Sema, CUDA Sema, ARM vector helpers, and LLVM utilities such as `SmallVector`, `DenseSet`, `APFloat`, `APSInt`, and `ScopeExit`.

**Integration role:** This is a central semantic engine file. It feeds overload candidate creation/ranking, implicit conversion checking, overload diagnostics, reference initialization, member-call object binding, and language-extension compatibility. Many front-end features route through these routines before AST construction or diagnostics are finalized.

**Risks and sharp edges:**

- Conversion ranking is extremely order-sensitive; adding a new `ImplicitConversionKind` requires updating rank/name arrays and comparison logic consistently.
- Many branches are language-mode dependent: C vs C++, C++11/20/23, C23, Objective-C ARC, CUDA, HLSL, OpenCL, MSVC compatibility, NativeHalf, and target-specific vector ABIs.
- Several comments note FIXME areas around memory ownership for deduction failure data, exact standard wording, template parameter matching, reference/function binding ranking, and list-initialization ambiguity.
- Recursive conversion paths are controlled by flags like `SuppressUserConversions`; incorrect use can cause invalid overload choices or recursion.
- Objective-C lifetime and pointer conversions can be accepted but marked incompatible/warning-worthy, so callers must preserve `IncompatibleObjC` and lifetime flags.
- Reference binding and explicit object parameter logic depends on subtle value category and qualifier behavior.

**Study notes:**

- Start with `TryCopyInitialization` as the high-level dispatcher, then follow into `TryListConversion`, `TryReferenceInit`, or `TryImplicitConversion`.
- For overload ranking, read `CompareImplicitConversionSequences` first, then `CompareStandardConversionSequences`.
- For declaration identity, focus on `IsOverloadOrOverrideImpl`; it encodes many modern C++ rules including constraints and explicit object parameters.
- For extension behavior, inspect isolated helpers: `IsVectorConversion`, `IsMatrixConversion`, `IsFunctionConversion`, `isObjCPointerConversion`, and overflow behavior type helpers.
- The visible chunk ends mid-function in `PerformImplicitObjectArgumentInitialization`; conclusions about final diagnostics there require the remaining chunks.
