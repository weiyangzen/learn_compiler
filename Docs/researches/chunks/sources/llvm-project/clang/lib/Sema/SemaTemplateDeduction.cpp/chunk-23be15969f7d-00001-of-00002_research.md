## `sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp`

Partial view of Clang Sema’s C++ template argument deduction implementation. This chunk covers the core deduction engine for type/template/non-type arguments, pack deduction, explicit argument substitution, function-call deduction, overload-set handling, `auto` deduction, return type deduction, and function template partial ordering.

**Purpose**
- Implements semantic rules for C++ template argument deduction across:
  - type matching (`DeduceTemplateArgumentsByTypeMatch`)
  - template-id matching (`DeduceTemplateSpecArguments`)
  - non-type template parameters (`DeduceNonTypeTemplateArgument`)
  - function-call deduction
  - conversion function deduction
  - partial specialization matching
  - function template partial ordering
  - placeholder / `auto` deduction
- Encodes many C++ standard rules and defect-report workarounds directly in control flow and comments.

**Important Symbols**
- `TemplateDeductionFlags`: controls deduction behavior, including qualifier ignoring, reference handling, derived-class matching, non-dependent skipping, compatible function types, and conversion-function reference handling.
- `PartialOrderingKind`: distinguishes normal deduction from partial ordering in call and non-call contexts.
- `PackFold`: controls whether parameter packs, argument packs, or both are folded during deduction.
- `NonTypeOrVarTemplateParmDecl`: wrapper over `NonTypeTemplateParmDecl` and certain `TemplateTemplateParmDecl`s used for NTTP, variable template, and concept-template deduction.
- `DeducedPack` / `PackDeductionScope`: central mechanism for saving, clearing, accumulating, merging, and validating deductions for parameter packs.
- `checkDeducedTemplateArguments`: merges two deductions for the same parameter and detects inconsistencies.
- `ConvertDeducedTemplateArguments`: converts raw deduced arguments into checked template arguments, applying defaults and handling packs.
- `FinishTemplateArgumentDeduction`: several overloads finalize deduction for function templates, partial specializations, and type-based deduction.
- `SubstituteExplicitTemplateArguments`: validates explicit template args and substitutes them into function parameter / return types.
- `DeduceAutoType`, `SubstAutoType*`, `ReplaceAutoType*`: placeholder type deduction and replacement utilities.
- `getMoreSpecializedTemplate`, `isAtLeastAsSpecializedAs`, `getMostSpecialized`: function template partial ordering and ambiguity resolution.

**Dependencies**
- Heavy Clang AST/Sema integration:
  - AST nodes: `Expr`, `QualType`, `TemplateArgument`, `FunctionProtoType`, `CXXRecordDecl`, `FunctionTemplateDecl`, `AutoType`, etc.
  - Sema services: substitution, diagnostics, constraint checking, overload resolution, return type deduction, instantiation scopes.
  - Constraint machinery: `AssociatedConstraint`, `ConstraintSatisfaction`, `CheckConstraintSatisfaction`, `IsAtLeastAsConstrained`.
- LLVM utilities:
  - `SmallVector`, `SmallBitVector`, `SmallPtrSet`, `DenseMap`, `MapVector`, `FoldingSetNodeID`, `APSInt`, `APInt`, `SaveAndRestore`.
- ABI / binary-tooling relevance is indirect: this code affects semantic identity of selected overloads, specializations, function types, calling conventions, exception specs, and template instantiations that downstream codegen/debug info depend on.

**Integration Role**
- Acts as a core Sema backend for template resolution decisions.
- Feeds overload resolution by producing function template specializations or deduction failure reasons.
- Integrates with diagnostics through `TemplateDeductionInfo`, including mismatched arguments, incomplete packs, constraints, substitution failures, and suppressed diagnostics.
- Bridges deduction and instantiation:
  - raw deductions are merged,
  - checked against template parameter constraints,
  - substituted into declarations/types,
  - then revalidated for consistency.
- Supports language-version-sensitive behavior, including C++17 forwarding references / NTTP type deduction, C++20 constraints and immediate functions, C++23 placeholder return non-deduction, and provisional C++26 partial-ordering behavior.

**Risks**
- Pack deduction is complex and stateful. `PackDeductionScope` mutates `Deduced`, tracks nested pending packs, partial substitutions, fixed expansions, deferred deductions, and mismatched arity. Small changes can affect variadic templates broadly.
- Many code paths intentionally treat contexts as non-deduced rather than failures. Changing return values between `Success`, `NonDeducedMismatch`, `Incomplete`, and `MiscellaneousDeductionFailure` can alter overload sets.
- Qualifier handling is subtle across reference parameters, conversion functions, ARC lifetimes, address spaces, arrays, and opaque dependent types.
- Several comments mark unresolved or provisional standard behavior: CWG2398, CWG2982, CWG2160, CWG1432, CWG1395, CWG2369, exception-spec deduction, and pack arity handling.
- Function type compatibility includes Clang-specific adjustments for calling convention, noreturn, exception specs, Objective-C, CUDA, OpenCL, blocks, vectors, matrices, address spaces, HLSL-related type classes, and `_BitInt`.
- `FinishTemplateArgumentDeduction` has duplicated variants; comments note deduplication is needed, increasing maintenance risk.

**Study Notes**
- Start with the deduction pipeline:
  1. compare `P` and `A` via `DeduceTemplateArgumentsByTypeMatch`
  2. merge deductions with `checkDeducedTemplateArguments`
  3. convert/check/default missing args with `ConvertDeducedTemplateArguments`
  4. substitute and validate in `FinishTemplateArgumentDeduction`
- For call deduction, read:
  - `AdjustFunctionParmAndArgTypesForDeduction`
  - `DeduceTemplateArgumentsFromCallArgument`
  - public `Sema::DeduceTemplateArguments(FunctionTemplateDecl *, ..., ArrayRef<Expr *>, ...)`
- For pack behavior, focus on `PackDeductionScope::addPacks`, `nextPackElement`, and `finish`.
- For partial ordering, follow:
  - `isAtLeastAsSpecializedAs`
  - `CheckDeductionConsistency`
  - `getMoreSpecializedTemplate`
- For `auto`, this chunk uses a synthetic one-parameter function-template model: create `TemplParam`, replace `auto` with that parameter, deduce from initializer, then substitute the final type back into the original type location.
