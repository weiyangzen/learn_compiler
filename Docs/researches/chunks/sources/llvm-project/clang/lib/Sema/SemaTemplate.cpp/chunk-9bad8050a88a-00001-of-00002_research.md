## `sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp`

Partial view of Clang’s C++ template semantic analysis implementation. This chunk covers template-name lookup, template parameter creation/checking, constraints/concepts attachment, template-id type construction, builtin template handling, class and variable template specialization setup, default template argument substitution, and template argument list validation.

Purpose:
- Implements core `Sema` operations for C++ templates: recognizing template names, validating template parameters and arguments, constructing template specialization types/expressions, diagnosing invalid template usage, and managing specialization declarations.
- Bridges parser-facing representations such as `ParsedTemplateArgument`, `TemplateIdAnnotation`, `CXXScopeSpec`, and `ASTTemplateArgsPtr` into semantic AST structures such as `TemplateArgumentLoc`, `TemplateArgumentListInfo`, `TemplateSpecializationType`, `ConceptSpecializationExpr`, and specialization decls.

Important symbols and logic:
- Template lookup/name classification:
  - `getTemplateParamsRange`
  - `Sema::getTemplateDepth`
  - `Sema::getAsTemplateNameDecl`
  - `Sema::LookupTemplateName`
  - `Sema::isTemplateName`
  - `Sema::ActOnTemplateName`
  - Handles injected-class-names, dependent scopes, `template` keyword diagnostics, assumed template names, typo correction, function templates, variable templates, concepts, and builtin pack-producing templates.
- Template parameter construction:
  - `ActOnTypeParameter`
  - `ActOnNonTypeTemplateParameter`
  - `ActOnTemplateTemplateParameter`
  - `ActOnTemplateParameterList`
  - Checks shadowing, parameter packs, default arguments, valid declaration specifiers, constrained placeholders, and C++20 structural NTTP requirements.
- Constraints and concepts:
  - `CheckTypeConstraint`
  - `BuildTypeConstraint`
  - `AttachTypeConstraint`
  - `formImmediatelyDeclaredConstraint`
  - `CheckConceptTemplateId`
  - `ConstraintExpressionDependsOnEnclosingTemplate`
  - Builds concept references and immediately-declared constraints, including fold expressions for constrained packs.
- Template argument processing:
  - `translateTemplateArgument`
  - `translateTemplateArguments`
  - `makeTemplateArgumentListInfo`
  - `CheckTemplateTypeArgument`
  - `CheckTemplateArgument`
  - `CheckTemplateArgumentList`
  - Converts parser arguments, validates type/non-type/template-template arguments, handles default argument substitution, packs, canonical/sugared converted arguments, and constraint satisfaction.
- Template-id type construction:
  - `CheckTemplateIdType`
  - `ActOnTemplateIdType`
  - `ActOnTagTemplateIdType`
  - Handles alias templates, class template specializations, dependent specializations, current instantiation canonicalization, builtin templates, and diagnostics for non-type template use in type contexts.
- Builtin template support:
  - `checkBuiltinTemplateIdType`
  - `builtinCommonTypeImpl`
  - Supports visible builtin kinds:
    - `__make_integer_seq`
    - `__type_pack_element`
    - `__builtin_common_type`
    - `__hlsl_spirv_type`
    - `__builtin_dedup_pack`
  - Includes HLSL/SPIR-V operand validation via `checkHLSLSpirvTypeOperand`.
- Specializations:
  - `CheckClassTemplate`
  - `ActOnVarTemplateSpecialization`
  - `CheckVarTemplateId`
  - `CheckTemplatePartialSpecialization`
  - `CheckDeductionGuideTemplate`
  - Handles redeclarations, friend templates, partial specialization ordering/deducibility, explicit specialization timing, and variable template instantiation.
- Diagnostics helpers:
  - `DiagnoseUnknownTemplateName`
  - `diagnoseExprIntendedAsTemplateName`
  - `DiagnoseUninstantiableTemplate`
  - `DiagnoseTemplateParameterShadow`
  - `diagnoseMissingTemplateArguments`
  - `findFailedBooleanCondition`
  - Includes targeted recovery/fix-it behavior for missing `template`, missing `typename`, invalid default args, invalid NTTP types, specialization-after-instantiation, and failed `enable_if_t` conditions.

Dependencies:
- Heavy integration with Clang AST, Sema, diagnostics, lookup, overload, template deduction, concepts, type system, and source-location infrastructure.
- Includes notable dependencies:
  - `clang/AST/*` for declarations, expressions, types, concepts, template names.
  - `clang/Sema/*` for scope, lookup, overload, initialization, deduction, CUDA, parsed templates.
  - LLVM ADTs and support utilities such as `SmallBitVector`, `StringExtras`, `Casting`, `SaveAndRestore`.
- Uses `TreeTransform.h` and many internal `Sema` facilities such as `ContextRAII`, `LocalInstantiationScope`, `InstantiatingTemplate`, `SFINAETrap`, `EnterExpressionEvaluationContext`, `LookupResult`, and `TemplateDeductionInfo`.

Integration role:
- This file is a central implementation unit behind parser actions for C++ template syntax.
- It creates AST nodes consumed by later semantic phases and instantiation logic.
- It coordinates lookup, diagnostics, template argument conversion, constraint checking, and declaration creation.
- It also participates in ABI/binary-tooling-relevant behavior indirectly by determining canonical template specialization types, specialization declarations, structural NTTP validity, and HLSL SPIR-V inline type construction.

Risks and sharp edges visible in this chunk:
- Several FIXME comments indicate known semantic gaps:
  - Template lookup into vector and Objective-C object/interface types.
  - Ambiguous C++03 member template lookup recovery.
  - Concept/canonicalization issues around `DependentDecltypeType`.
  - Incomplete handling of friend template defaults and dependent friend declarations.
  - Builtin template pack expansion unsupported in some contexts.
- Many paths perform recovery after diagnostics; downstream code may see synthesized or invalid declarations/types.
- Template argument validation maintains both sugared and canonical converted forms; mismatches here can affect canonical type identity and specialization lookup.
- Default template arguments are merged across declarations/modules, with reachability and module ownership affecting diagnostics.
- Partial specialization checking depends on deduction and ordering; ambiguous or non-deducible cases are diagnosed but may still leave declarations in AST form.
- `IsLibstdcxxStdFormatKind` is a targeted compatibility workaround for libstdc++ 15.1 `std::format_kind`, gated by preprocessor library-version detection.

Study notes:
- Read `LookupTemplateName`, `isTemplateName`, and `ActOnTemplateName` together; they define how parser ambiguity around `<` becomes semantic template recognition.
- Read `CheckTemplateArgumentList` after the individual `CheckTemplateArgument` overload logic; it is the main driver for arity, packs, defaults, canonicalization, and constraints.
- `CheckTemplateIdType` is the main type-building path and is where alias templates, builtin templates, dependent specializations, and class template specializations diverge.
- Constraint handling is split between parsing-time attachment to template parameters and use-time concept specialization checking.
- Variable template logic mirrors class template specialization concepts but has its own partial specialization matching and instantiation path.
