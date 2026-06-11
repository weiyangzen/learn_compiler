## `sources/llvm-project/clang/lib/Sema/SemaTypeTraits.cpp`
Purpose: central semantic implementation for Clang’s builtin and standard-adjacent type traits, including evaluation, completeness checks, diagnostics, and newer C++26 relocation/property logic.

- Important symbols/configuration:
  - `LookupSpecialMemberFromXValue`, `hasSuitableConstructorForRelocation`, `hasSuitableMoveAssignmentOperatorForRelocation`, `IsDefaultMovable`, `IsEligibleForTrivialRelocation` implement C++26-style relocation/default-movable rules via overload resolution against xvalue arguments.
  - `Sema::CheckCXX2CRelocatable`, `Sema::IsCXXTriviallyRelocatableType(...)` cache and expose relocation facts through `ASTContext::CXXRecordDeclRelocationInfo`.
  - `CheckUnaryTypeTraitTypeCompleteness` is the policy gate for which traits require complete types, with explicit handling for standard rules, GCC compatibility, and HLSL-only traits.
  - `EvaluateUnaryTypeTrait`, `EvaluateBinaryTypeTrait`, `EvaluateBooleanTypeTrait`, `EvaluateSizeTTypeTrait` are the main evaluators for unary/binary/constructibility/`size_t` traits.
  - `DiagnoseBuiltinDeprecation` maps deprecated builtins to modern replacements.
  - `DiagnoseTypeTraitDetails` plus `ExtractTypeTraitFromExpression` produce reasoned follow-up diagnostics for failed traits, including support for builtin traits and some `std::is_*` shapes.
- Dependencies:
  - Heavy use of `Sema`, `ASTContext`, `QualType`, `TypeTraitExpr`, overload resolution helpers, initialization sequencing, and exception-spec resolution.
  - HLSL hooks through `SemaHLSL.h` for `UTT_IsIntangibleType`, typed resource compatibility, constant-buffer compatibility, and scalarized layout compatibility.
  - Objective-C lifetime semantics and pointer-auth queries affect scalar, destruction, assignability, and relocatability decisions.
- Integration role:
  - This file sits on the semantic boundary between parser-produced trait syntax and AST constant expressions.
  - It also feeds richer diagnostics for failed concept/trait-style checks by reconstructing why a trait was false.
  - The relocation/equality-comparability pieces encode language evolution and ABI-relevant object-property rules in one place.
- Risks:
  - Behavior is intentionally mixed between standard wording, GCC/MSVC/Embarcadero compatibility, and Clang extensions; small edits can silently change library portability.
  - Many paths simulate overload resolution or initialization in unevaluated/SFINAE contexts; subtle changes in lookup or exception-spec handling can cause false positives/negatives.
  - Relocation and equality-comparison logic depend on cached AST facts and recursive record traversal; invalidation/canonicalization mistakes would be hard to spot.
  - Diagnostics are policy-rich and duplicated across several trait-specific helpers, so consistency regressions are possible.
- Study notes:
  - Read in layers: completeness gating first, then unary/binary evaluators, then trait-detail diagnostics.
  - The relocation path is the most novel part: it relies on actual overload selection rather than only triviality flags.
  - The constructibility/assignability traits are implemented by building invented expressions and `InitializationSequence`s, which is the core semantic pattern reused across several traits.

## `sources/llvm-project/clang/lib/Sema/SemaWasm.cpp`
Purpose: WebAssembly-specific semantic checks for builtins and import/export attributes.

- Important symbols/configuration:
  - `CheckWasmBuiltinArgIsTable`, `CheckWasmTableElement`, `CheckWasmBuiltinArgIsInteger` are the shared validators for wasm table builtins.
  - Builtin handlers cover `ref.null extern`, `ref.null func`, `ref.is_null extern`, and table operations: `get`, `set`, `size`, `grow`, `fill`, `copy`.
  - `BuiltinWasmRefNullFunc` synthesizes a special funcref-annotated pointer type using `LangAS::wasm_funcref` and `attr::WebAssemblyFuncref`.
  - `BuiltinWasmTestFunctionPointerSignature` validates a function pointer and applies ABI-specific restrictions for `"experimental-mv"` by rejecting struct/union params and returns.
  - `CheckWebAssemblyBuiltinFunctionCall` is the builtin dispatcher keyed by `WebAssembly::BI_*`.
  - `mergeImportModuleAttr`, `mergeImportNameAttr`, and the `handleWebAssembly*Attr` methods enforce attribute merge/placement rules and attach `UsedAttr` where needed.
- Dependencies:
  - Uses `ASTContext` type construction, `TargetInfo` for ABI checks, builtin IDs from `TargetBuiltins.h`, and semantic attribute helpers from `Attr.h` / `Sema.h`.
  - Relies on WebAssembly reference-type predicates (`isWebAssemblyReferenceType`, `isWebAssemblyExternrefType`) already defined in type system support.
- Integration role:
  - This is the wasm target hook that validates builtin calls after general call formation but before later lowering/codegen.
  - It also governs source-level import/export attributes, so it influences symbol metadata consumed downstream by the backend/object writer.
- Risks:
  - Table validation is type-shape-based (`ArrayType` with wasm reference element); any frontend representation change for wasm tables would require coordinated updates here.
  - Type matching uses `hasSameType` on underlying pointers/types after dropping “insignificant qualifiers” by comment rather than explicit normalization, so representation details matter.
  - Attribute merging is permissive on duplicates but warns on mismatches; changes here affect source compatibility and duplicate-declaration behavior.
- Study notes:
  - The file is small and mostly dispatcher-style. The main semantic special case worth studying is how funcref/externref types are materialized and validated.
  - The ABI check in `BuiltinWasmTestFunctionPointerSignature` is the only place here where target ABI materially changes acceptance rules.

## `sources/llvm-project/clang/lib/Sema/SemaX86.cpp`
Purpose: x86-specific semantic validation for builtin immediates, rounding/SAE controls, gather/scatter scales, AMX tile register operands, and a few x86 attributes.

- Important symbols/configuration:
  - `CheckBuiltinRoundingOrSAE` is a large builtin-ID classifier that identifies which argument encodes rounding/SAE and whether RC bits are allowed; it enforces the accepted immediate encodings.
  - `CheckBuiltinGatherScatterScale` validates gather/scatter scale immediates to `{1,2,4,8}`.
  - `CheckBuiltinTileArgumentsRange`, `CheckBuiltinTileDuplicate`, `CheckBuiltinTileRangeAndDuplicate`, `CheckBuiltinTileArguments` validate AMX tile register immediates in `[0,7]` and catch duplicates where required.
  - `isX86_32Builtin` and the early guard in `CheckBuiltinFunctionCall` reject 32-bit-only builtins on non-x86-32 targets.
  - `CheckBuiltinFunctionCall` is the main dispatcher: first target-wide special checks, then a very large immediate-range switch using `BuiltinConstantArgRange`.
  - `handleAnyInterruptAttr` enforces x86/x86_64 interrupt handler signatures: function prototype, `void` return, 1 or 2 args, first arg pointer, optional second arg exact-width unsigned integer.
  - `handleForceAlignArgPointerAttr` accepts only function-ish declarations and deliberately ignores function pointer cases without warning.
  - `checkTargetClonesAttr` parses/validates `target_clones` fragments, checks CPUs/features through `TargetInfo`, warns on duplicates/mixed syntax, and requires `default`.
- Dependencies:
  - Depends on `TargetBuiltins.h` builtin ID tables, `TargetInfo`/`Triple` for arch checks and feature validation, and generic Sema constant-argument helpers.
  - Uses `llvm::APSInt` for immediate extraction and `std::bitset` for AMX tile duplicate tracking.
- Integration role:
  - This file is the x86 semantic gatekeeper for builtin-call correctness before lowering to x86 intrinsics/instructions.
  - It also enforces frontend correctness for x86-specific attributes that later affect calling convention, code generation, and function multiversioning.
- Risks:
  - The builtin validation logic is heavily hardcoded by builtin ID and argument index; drift between builtin definitions and these switches is a maintenance hazard.
  - Large switch tables are easy to regress when adding new intrinsics or changing signatures.
  - Several checks intentionally warn-as-error rather than hard fail for out-of-range immediates, which preserves dead-code/template behavior but can hide mistakes if diagnostics policy changes.
  - `checkTargetClonesAttr` mixes parsing, validation, dedup detection, and mangling-affecting accumulation; subtle parsing changes can affect ABI-visible multiversion names.
- Study notes:
  - Read `CheckBuiltinFunctionCall` as the central control flow and treat the helper switches as data tables embedded in code.
  - The AMX tile checks and `target_clones` validation are the most structurally distinct logic; the rest is mostly immediate-policy enforcement for many builtin families.
