## `sources/llvm-project/clang/lib/Sema/SemaTemplateInstantiateDecl.cpp` Chunk Notes

**Purpose:**  
This chunk covers Clang semantic instantiation logic for template declarations, especially constructor member initializers, mapping template-pattern declarations to instantiated declarations, and draining pending implicit instantiations for functions and variables.

**Important Symbols / Logic:**

- `Sema::InstantiateMemInitializers`
  - Instantiates written constructor mem-initializers from a template constructor into a new constructor.
  - Handles base/member/indirect-member/delegating initializers.
  - Special-cases pack-expansion initializers using:
    - `collectUnexpandedParameterPacks`
    - `CheckParameterPacksForExpansion`
    - `ArgPackSubstIndexRAII`
  - Rebuilds instantiated initializers through:
    - `SubstInitializer`
    - `SubstType`
    - `BuildBaseInitializer`
    - `BuildDelegatingInitializer`
    - `BuildMemberInitializer`
    - `ActOnMemInitializers`
  - Marks declarations invalid on failed substitution or rebuild.

- `isInstantiationOf(...)` overloads
  - A family of helpers that determine whether one declaration is an instantiation of another.
  - Covers:
    - `ClassTemplateDecl`
    - `FunctionTemplateDecl`
    - `ClassTemplatePartialSpecializationDecl`
    - `CXXRecordDecl`
    - `FunctionDecl`
    - `EnumDecl`
    - `UsingDecl`
    - `UsingShadowDecl`
    - unresolved using declarations
    - static data members
  - Most variants walk canonical declarations and `getInstantiatedFrom...` chains.

- `findInstantiationOf`
  - Searches a declaration range for the instantiated form of a pattern declaration using `isInstantiationOf`.

- `Sema::FindInstantiatedContext`
  - Maps a dependent declaration context to its instantiated context through `FindInstantiatedDecl`.

- `isDependentContextAtLevel`
  - Determines whether a context is dependent relative to the retained outer template levels.
  - Important for partial substitution, where outer templates may intentionally remain dependent.

- `Sema::FindInstantiatedDecl`
  - Core lookup/mapping routine for finding the instantiated declaration corresponding to a template-pattern declaration.
  - Handles local declarations through `CurrentInstantiationScope`.
  - Supports parameter packs via `ArgPackSubstIndex`.
  - Leaves template parameters mapped to themselves during partial substitution when no concrete arguments exist yet.
  - Lazily instantiates some local declarations used before definition, including local classes, enums, labels, and certain typedefs in deduction-guide contexts.
  - Handles dependent records, class-template specializations, member class instantiations, implicit deduction guides, and contexts involving partial or explicit specializations.
  - Performs lookup in instantiated parent contexts and diagnoses missing members when appropriate.

- `Sema::PerformPendingInstantiations`
  - Processes pending implicit instantiations.
  - Prioritizes local pending instantiations before global ones.
  - Instantiates function definitions via `InstantiateFunctionDefinition`.
  - Handles multiversioned functions using `forEachMultiversionedFunctionVersion`.
  - Instantiates static data members and variable template specializations through `InstantiateVariableDefinition`.
  - Defers some pending work for PCH/template-at-end-of-TU cases.

- `Sema::PerformDependentDiagnostics`
  - Replays dependent diagnostics from a pattern declaration context.
  - This visible chunk only handles dependent access diagnostics via `HandleDependentAccessCheck`.

**Dependencies / Integration Points:**

- Heavily integrated with Clang AST declaration types: `NamedDecl`, `DeclContext`, `CXXRecordDecl`, `FunctionDecl`, `VarDecl`, `EnumDecl`, `UsingDecl`, `UsingShadowDecl`, `FieldDecl`, `LabelDecl`, template declarations, and specialization declarations.
- Depends on Sema substitution and rebuild machinery:
  - `SubstDecl`
  - `SubstType`
  - `SubstInitializer`
  - `SubstDeclarationNameInfo`
  - `CheckTemplateIdType`
- Uses template argument state through `MultiLevelTemplateArgumentList`.
- Uses local-instantiation tracking via `CurrentInstantiationScope`.
- Interacts with diagnostics, invalid-declaration propagation, and Clang’s template specialization kind model.
- ABI/binary relevance is indirect: this code determines which function and variable template definitions are instantiated, which affects emitted declarations/definitions downstream.

**Risks / Fragile Areas:**

- Declaration matching is subtle. `isInstantiationOf` falls back to name equality in some cases, but uses richer canonical and instantiated-from chains for known declaration kinds.
- Anonymous and unnamed declarations require full declaration-context scans, which are explicitly marked as a FIXME.
- `FindInstantiatedDecl` has many special cases for local declarations, lambdas, deduction guides, parameter packs, invalid declarations, and partial substitution. Small changes can affect template correctness broadly.
- Some paths rely on assertions, for example label handling and pack-substitution assumptions.
- Missing instantiated declarations can lead to diagnostics, silent recovery for invalid code, or `llvm_unreachable`, depending on context.
- Deduction-guide handling constructs a template-id type from innermost template arguments; invalid or dependent results are handled carefully to avoid assertion failures.

**Study Notes:**

- This chunk is about mapping “template pattern world” declarations to “instantiated world” declarations.
- `FindInstantiatedDecl` is the central function to study first; the many `isInstantiationOf` helpers exist to support its lookup step.
- Constructor initializer instantiation is separate but follows the same pattern: substitute expressions/types, map referenced members, rebuild semantic AST nodes.
- Pending instantiation processing shows how Clang defers template body work and later materializes function or variable definitions when needed.
- The code is defensive around invalid declarations and incomplete instantiation state, reflecting that template instantiation often runs during recovery from earlier semantic errors.
