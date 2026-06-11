## `sources/llvm-project/clang/lib/Sema/SemaTemplate.cpp`

Partial view of Clang semantic analysis for C++ templates, focused on template argument checking, specialization rules, explicit instantiation, typename handling, concept definitions, and module visibility checks.

**Purpose**
This chunk implements major `Sema` routines for validating and building template-related AST state: type and non-type template arguments, template-template arguments, partial/explicit specializations, explicit instantiations, concept declarations, dependent typename/tag types, and reconstruction of dependent types in the current instantiation.

**Important Symbols**
- `Sema::CheckTemplateArgument(TypeSourceInfo *)`: rejects variably modified and overload pseudo-types; warns/errors for local or unnamed types in template arguments.
- `isNullPointerValueTemplateArgument`: evaluates whether an expression is a valid null pointer/member-pointer template argument, including diagnostics and fix-its for untyped null constants.
- `Sema::CheckTemplateArgument(NamedDecl *, QualType, Expr *, ...)`: central non-type template argument checker. Handles deduced `auto` NTTPs, dependent arguments, class-type NTTPs, C++17 converted constant expressions, pre-C++17 integral/pointer/reference/member-pointer rules, overload resolution, and canonical/sugared `TemplateArgument` construction.
- `CheckTemplateArgumentAddressOfObjectOrFunction`: validates declaration-address NTTPs, linkage, object/function/member restrictions, MS extension behavior, reference/pointer compatibility, and marks referenced declarations.
- `CheckTemplateArgumentPointerToMember`: validates `&Class::member`, null member pointers, dependent substitutions, and member-pointer conversions.
- `Sema::CheckTemplateTemplateArgument` / `CheckDeclCompatibleWithTemplateTemplate`: validate template-template parameter kind compatibility and specialization/constraint matching.
- `Sema::TemplateParameterListsAreEqual` and `MatchTemplateParameterKind`: compare template parameter lists, packs, NTTP types, nested template parameters, constraints, and requires clauses.
- `Sema::ActOnClassTemplateSpecialization`: builds explicit or partial class template specialization declarations, checks scope, arguments, defaults, redefinitions, attributes, and friend handling.
- `Sema::ActOnExplicitInstantiation` overloads: handle explicit instantiation for class templates, member classes, functions, static data members, and variable templates.
- `Sema::CheckFunctionTemplateSpecialization`, `CheckMemberSpecialization`, `CheckSpecializationInstantiationRedecl`: enforce specialization matching and ordering against prior implicit/explicit instantiations.
- `Sema::ActOnStartConceptDefinition`, `ActOnFinishConceptDefinition`, `CheckConceptRedefinition`: create and validate concepts.
- `Sema::ActOnTypenameType`, `CheckTypenameType`, `ActOnDependentTag`: build dependent and resolved type forms from typename/tag syntax.
- `CurrentInstantiationRebuilder`: `TreeTransform` helper used by `RebuildTypeInCurrentInstantiation`, `RebuildExprInCurrentInstantiation`, and related functions.
- `ExplicitSpecializationVisibilityChecker`: module-aware visibility/reachability checks for explicit and partial specializations.

**Dependencies**
This code is tightly coupled to Clang AST and Sema infrastructure:
- AST types/declarations: `TemplateArgument`, `TemplateParameterList`, `TemplateDecl`, `ClassTemplateSpecializationDecl`, `FunctionDecl`, `VarDecl`, `ConceptDecl`, `CXXRecordDecl`, `NonTypeTemplateParmDecl`.
- Expression/type machinery: `Expr`, `QualType`, `TypeSourceInfo`, `APValue`, `APSInt`, `NestedNameSpecifier`, `TypeLocBuilder`.
- Semantic helpers: overload resolution, template deduction, constraint comparison, initialization, constant evaluation, linkage checks, attribute processing, module visibility.
- Diagnostics: extensive use of `Diag`, `NoteTemplateParameterLocation`, `FixItHint`, and compatibility diagnostics.

**Integration Role**
This is a core semantic gate between parsed template syntax and valid Clang AST representation. It converts parser-level template arguments and declarations into canonical semantic forms, diagnoses standard violations and extensions, updates specialization kind state, triggers instantiation, and records explicit-instantiation syntax for downstream consumers. CodeGen, AST serialization, diagnostics, modules, and tooling all rely on the correctness of the `TemplateArgument` and specialization state produced here.

**Risks**
- Many paths mutate existing AST declarations, often with FIXME notes about missing AST mutation listener notifications. This is risky for modules, serialization, and incremental consumers.
- Specialization ordering is subtle: incorrect `TSK_*` transitions can silently change whether code is instantiated, ignored, or diagnosed.
- C++ standard-version branching is dense, especially around C++11 null pointer arguments, C++17 converted constant expressions, C++20 constraints/subobjects, and C++23 exception specifications.
- ABI/platform behavior differs for Microsoft ABI, MinGW/Cygwin, DLL import/export, CUDA target attributes, and HLSL packing.
- Some comments explicitly identify incomplete areas: pointer-to-member conversions lacking retained cast paths, matrix template argument lowering unsupported, dependent template name handling FIXME, and constraint/exception-spec edge cases.
- Diagnostics and recovery often continue after errors by constructing dependent or fallback AST nodes; changes here can affect later diagnostic quality or crash resistance.

**Study Notes**
- Start with `Sema::CheckTemplateArgument(...)` for NTTP behavior; it branches by standard mode and parameter type.
- Track both `SugaredConverted` and `CanonicalConverted`: callers need source-preserving and canonical template argument forms.
- For explicit specialization/instantiation, follow the sequence: lookup/match target, validate scope, compare against previous specialization kind, mutate/create declaration, then instantiate or record syntax.
- `CheckSpecializationInstantiationRedecl` is the central policy table for legal transitions among implicit instantiation, explicit specialization, explicit instantiation declaration, and explicit instantiation definition.
- Constraint handling appears in multiple layers: template-template parameter matching, parameter-list equivalence, concepts, member specialization overload selection, and requires-clause comparison.
- Module visibility checks are separated into `checkSpecializationVisibility` and `checkSpecializationReachability`, selected based on language/module mode.
