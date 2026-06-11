## `sources/llvm-project/clang/lib/Sema/SemaBoundsSafety.cpp`

Purpose: semantic checks for bounds-safety count attributes, especially `__counted_by`, `__counted_by_or_null`, `__sized_by`, and related field / pointer usage rules. The file validates both attribute placement on fields and later use sites where incomplete pointee types make bounds computation impossible.

Important symbols:
- `getCountAttrKind` maps `(CountInBytes, OrNull)` into `CountAttributedType::DynamicCountPointerKind`.
- `CheckCountedByAttrOnField` is the main declaration-time validator. It rejects unions, non-pointer/non-FAM fields, non-flexible arrays, bad pointee categories, and non-integer / non-field count expressions.
- `GetEnclosingNamedOrTopAnonRecord` and same-struct checks handle anonymous/unnamed record nesting when validating the count field reference.
- `GetCountedByAttrOnIncompletePointee` detects `counted_by` pointer types whose pointee remains incomplete.
- `CheckAssignmentToCountAttrPtrWithIncompletePointeeTy`, `BoundsSafetyCheckAssignmentToCountAttrPtr`, `BoundsSafetyCheckInitialization`, and `BoundsSafetyCheckUseOfCountAttrPtr` enforce the “incomplete pointee is only tolerated until actual use/assignment” policy.
- `EmitIncompleteCountedByPointeeNotes` centralizes follow-up diagnostics, including “complete the type” and “consider `sized_by`” guidance.

Dependencies and integration:
- Deeply tied to Clang AST/Sema entities: `FieldDecl`, `CountAttributedType`, `InitializedEntity`, `AssignmentAction`, `Decl::isFlexibleArrayMemberLike`, and `LangOptions::BoundsSafety`.
- Uses diagnostic IDs extensively; behavior is partly policy-driven by language options (`BoundsSafety`, strict flex array level).
- Integrates into general Sema assignment / initialization / expression-use paths through the `BoundsSafetyCheck*` entry points.

Risks / edge cases:
- Incomplete pointee handling is intentionally split-phase: some declarations are accepted but later uses error. That policy is subtle and easy to regress.
- `void * __counted_by(...)` is specially allowed as GNU-like byte-sized behavior; downstream code must preserve that distinction.
- The Linux-kernel workaround downgrades one invalid flexible-array case to warning when bounds safety is off, so behavior depends on frontend mode.
- Attribute source-range recovery is approximate for fixup notes; the TODO around precise `TypeLoc` means diagnostics may point near, not exactly at, the attribute spelling.

Study notes:
- Read this as two layers: declaration validation (`CheckCountedByAttrOnField`) and use-time enforcement for incomplete pointees.
- The invalid pointee classification enum is the core of diagnostic selection.
- Same-record validation carefully treats anonymous structs/unions as a semantic nesting problem, not just lexical equality.

## `sources/llvm-project/clang/lib/Sema/SemaCUDA.cpp`

Purpose: CUDA/HIP semantic analysis for function/variable target classification, kernel launch configuration calls, host/device call legality, implicit attribute inference, and device-side initializer restrictions.

Important symbols:
- `IdentifyTarget` overloads classify parsed attrs, `FunctionDecl`, and `VarDecl` into CUDA host/device/global/host-device or variable placement categories.
- `ActOnExecConfigExpr` lowers `<<<...>>>` launch config syntax into runtime helper calls, with a separate device-side kernel-launch path that synthesizes placeholder arguments and defaulted launch parameters.
- `IdentifyPreference` encodes the host/device/global call-compatibility matrix and drives later diagnostics.
- `checkAllowedInitializer` and `HasAllowedCUDADeviceStaticInitializer` enforce CUDA rules for `__device__`, `__constant__`, and `__shared__` initializers and destructors.
- `maybeAddHostDeviceAttrs`, `MaybeAddConstantAttr`, `SetLambdaAttrs`, and `inferTargetForImplicitSpecialMember` implement implicit attribute propagation/inference.
- `CheckCall` is the central call-site validator; it defers or emits diagnostics depending on emission status and caller/callee target pairing.
- `CheckLambdaCapture` records deferred errors for reference captures crossing host/device boundaries.

Dependencies and integration:
- Hooks into many Sema subsystems: overload resolution, special-member lookup, template instantiation, emission-status tracking, deferred diagnostics, ASTContext caches/sets for CUDA bookkeeping.
- Depends heavily on `LangOptions` toggles such as `CUDAIsDevice`, `HIP`, `GPURelocatableDeviceCode`, `HIPStdPar`, `OffloadImplicitHostDeviceTemplates`, and `CUDAHostDeviceConstexpr`.
- Uses target-specific runtime decl lookup from `ASTContext` for helper names like `cudaConfigureCall`, `cudaLaunchDevice`, and `cudaGetParameterBuffer`.

Risks / edge cases:
- Behavior changes materially by compilation mode: host vs device pass, HIP vs CUDA, RDC on/off, and implicit HD functions. Many branches exist solely to avoid false positives in deferred-emission scenarios.
- `inferTargetForImplicitSpecialMember` can mark members with `CUDAInvalidTargetAttr` when base/field special members conflict; this is a fragile area because it depends on lookup results and template-instantiation context.
- Device-side kernel launch in HD functions is gated by both RDC and HIP restrictions; a wrong condition here changes accepted ASTs.
- `checkAllowedInitializer` mixes semantic legality, constant evaluation, and destructor emptiness rules; that path is important for ABI/runtime correctness of global device objects.

Study notes:
- The file is organized around target classification first, then enforcement.
- `IdentifyPreference` is the conceptual center; most later behavior reduces to that table.
- The deferred-diagnostic design matters: many “wrong-side” calls are tolerated in AST form until emission proves the path is real.

## `sources/llvm-project/clang/lib/Sema/SemaCXXScopeSpec.cpp`

Purpose: semantic construction and validation of C++ nested-name specifiers (`A::B::`, `decltype(...)::`, template-id qualifiers, `::`, and Microsoft `super::`), including dependent-scope handling and declarator-scope entry.

Important symbols:
- `computeDeclContext(QualType)` and `computeDeclContext(const CXXScopeSpec&, bool)` map types/scope-specifiers to the `DeclContext` used for lookup.
- `getCurrentInstantiationOf` identifies when a dependent type/specifier refers to the current instantiation.
- `RequireCompleteDeclContext` and `RequireCompleteEnumDecl` ensure lookup contexts are complete enough, including enum-definition visibility / instantiation checks.
- `BuildCXXNestedNameSpecifier` is the main engine: it performs qualified/unqualified lookup, dependent fallback formation, typo correction, ambiguity handling, Microsoft compatibility recovery, and final specifier extension.
- `ExtendNestedNameSpecifier` materializes the proper `TypeLoc`/`NestedNameSpecifierLoc` for type-based qualifiers.
- `ActOnCXXNestedNameSpecifier*` overloads build specific forms: ordinary identifiers, `decltype`, indexed pack types, and template-id qualifiers.
- `ShouldEnterDeclaratorScope`, `ActOnCXXEnterDeclaratorScope`, and `ActOnCXXExitDeclaratorScope` control whether the parser/Sema temporarily enter the qualifier’s declaration context.

Dependencies and integration:
- Uses parser-facing structures like `CXXScopeSpec`, `NestedNameSpecInfo`, `DeclSpec`, `TemplateArgumentListInfo`, and `TypeLocBuilder`.
- Integrates with name lookup, typo correction, missing-import diagnostics, template partial-specialization lookup, and instantiation support.
- Has language-mode branches for C++11 enums, MSVC compatibility, Objective-C context suppression, and SFINAE-sensitive recovery.

Risks / edge cases:
- Dependent lookup is intentionally conservative; when lookup fails in dependent contexts it often fabricates a dependent name type instead of diagnosing. That is correct but subtle.
- The `EnteringContext` path for partial specializations has a noted FIXME around constrained template parameters; diagnostics may be intentionally imperfect.
- C++03 member-access qualified lookup ambiguity is handled separately from C++11, so standard-version regressions are possible.
- Microsoft compatibility recovery can synthesize dependent qualifiers not present in source, which is useful but easy to misread during debugging.

Study notes:
- Read `BuildCXXNestedNameSpecifier` as the primary control-flow hub; most helpers exist to support one phase of that function.
- There are three recurring concerns: “what context are we looking in?”, “is the context complete/visible?”, and “if dependent, should we defer?”
- `SaveNestedNameSpecifierAnnotation` / `Restore...` show how parsed qualifier annotations preserve both semantic rep and location payload.

## `sources/llvm-project/clang/lib/Sema/SemaCast.cpp`

Purpose: semantic analysis for all major cast forms in C and C++: named casts, C-style/functional casts, `__builtin_bit_cast`, address-space casts, and many target-/language-specific extensions and warnings.

Important symbols:
- `CastOperation` is the central state machine. It stores source/destination types, result/value kind, `CastKind`, source ranges, placeholder state, and exposes `Check*` methods for each cast family.
- `TryCastResult` and `CastType` encode cast-attempt outcomes and diagnostic flavor.
- `CheckDynamicCast`, `CheckConstCast`, `CheckReinterpretCast`, `CheckStaticCast`, `CheckCXXCStyleCast`, `CheckCStyleCast`, `CheckBuiltinBitCast`, and `CheckAddrspaceCast` are the top-level semantic handlers.
- `TryStaticCast`, `TryConstCast`, `TryReinterpretCast`, `TryAddressSpaceCast`, plus helpers like `TryStaticDowncast`, `TryStaticImplicitCast`, and `TryLValueToRValueCast`, encode the rule ordering from the standards.
- `CastsAwayConstness` and `unwrapCastAwayConstnessLevel` implement a nuanced qualifier-stripping analysis across pointers, references, arrays, member pointers, and ObjC lifetime qualifiers.
- Numerous diagnostic helpers catch risky but permitted cases: `DiagnoseReinterpretUpDownCast`, `checkCastFunctionType`, `DiagnoseCallingConvCast`, `CheckCompatibleReinterpretCast`, `DiagnoseCastQual`, `DiagnoseBadFunctionCast`, `CheckNoDeref`.

Dependencies and integration:
- Very broad dependency surface: AST types/records/layout, initialization sequence machinery, Objective-C ARC checks, target info, HLSL/AMDGPU/RISCV helpers, vector/matrix rules, and diagnostics.
- Resulting `CastExpr` nodes are built through `BuildCXXNamedCast`, `BuildBuiltinBitCastExpr`, `BuildCStyleCastExpr`, and `BuildCXXFunctionalCastExpr`.
- Integrates with placeholder resolution, overload resolution, template specialization fixing, and language extensions across OpenCL, SYCL device, AltiVec, HLSL, ObjC ARC, Microsoft ABI, SVE/RVV, and WebAssembly table restrictions.

Risks / edge cases:
- Cast rule ordering is critical, especially for C-style casts where the implementation intentionally tries `const_cast`, then addrspace/static, then reinterpret semantics in standard order.
- The file mixes hard errors, extensions, warnings, and deferred target-specific legality checks; small changes can alter diagnostics without changing AST shape.
- Constness stripping analysis is sophisticated and easy to break for nested arrays/pointers/member pointers or ObjC lifetime qualifiers.
- Many platform-specific exceptions exist: Windows `FARPROC`, Microsoft calling conventions, OpenCL overlapping address spaces, CUDA/HLSL/ObjC pathways. Regressions can be target-mode specific.

Study notes:
- `CastOperation` is the right entry point for understanding flow; nearly all cast-building APIs construct one and delegate.
- For C++ casts, the `Try*` helpers model standard wording and ordering more directly than the top-level `Check*` methods.
- This file is both semantic validator and diagnostic policy layer; many functions exist primarily to preserve good diagnostics for borderline-valid code.
