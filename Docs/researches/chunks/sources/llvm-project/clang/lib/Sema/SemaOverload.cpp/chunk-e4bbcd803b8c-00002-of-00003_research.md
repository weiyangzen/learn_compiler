## `sources/llvm-project/clang/lib/Sema/SemaOverload.cpp` chunk 00002

**Purpose**

This chunk implements major parts of Clang C++/Objective-C overload resolution and contextual conversion handling. It covers contextual conversions to `bool` and Objective-C pointer types, converted constant expressions, overload candidate construction for functions/methods/templates/conversions/operators, builtin operator candidate generation, argument-dependent lookup candidate injection, and best-candidate ranking.

**Important Symbols / Configuration**

- `TryContextuallyConvertToBool`, `Sema::PerformContextuallyConvertToBool`: contextual `bool` conversion, including `nullptr -> bool` and AMDGPU predicate expansion.
- `BuildConvertedConstantExpression`, `CheckConvertedConstantExpression`, `Sema::EvaluateConvertedConstantExpression`: enforce converted constant expression rules, permitted conversion kinds, reference binding constraints, narrowing diagnostics, and constant folding.
- `Sema::PerformContextualImplicitConversion`: handles contextual class conversions to allowed target categories, with C++14 unique-target-type logic.
- `Sema::AddOverloadCandidate`, `AddMethodCandidate`, `AddTemplateOverloadCandidate`, `AddConversionCandidate`, `AddSurrogateCandidate`: populate `OverloadCandidateSet` with viability, conversions, constraints, CUDA checks, `enable_if`, explicitness, modules, address spaces, and multiversion handling.
- `BuiltinCandidateTypeSet` and `BuiltinOperatorOverloadBuilder`: collect candidate operand types and synthesize builtin operator overload candidates.
- `Sema::AddBuiltinOperatorCandidates`: dispatches builtin operator candidate generation by `OverloadedOperatorKind`.
- `Sema::AddArgumentDependentLookupCandidates`: adds ADL-discovered candidates and C++20 reversed operator candidates.
- `isBetterOverloadCandidate`: central overload ranking routine, including conversion quality, templates, constraints, rewritten candidates, deduction guides, `enable_if`, pass-object-size, CUDA preference, multiversioning, and constructor address-space tie-breaks.
- `OverloadCandidateSet::{BestViableFunction, BestViableFunctionImpl}`: selects the best viable candidate, handles deferred template candidates and ambiguity.
- Diagnostic helpers: `NoteOverloadCandidate`, `DiagnoseBadConversion`, `DiagnoseArityMismatch`, `DiagnoseBadDeduction`, `diagnoseDiagnoseIfAttrsWith`.

**Dependencies**

Visible dependencies are Clang semantic and AST infrastructure: `Sema`, `ASTContext`, `Expr`, `QualType`, `FunctionDecl`, `CXXMethodDecl`, `CXXConversionDecl`, `FunctionTemplateDecl`, `OverloadCandidateSet`, `ImplicitConversionSequence`, `StandardConversionSequence`, `ConstraintSatisfaction`, diagnostics, CUDA Sema support, Objective-C type/conversion support, HLSL parameter ABI metadata, module/linkage checks, and LLVM utilities such as `SmallVector`, `SmallSetVector`, `DenseSet`, `scope_exit`, and iterator helpers.

**Integration Role**

This code is a core overload-resolution engine for Clang Sema. It sits between name lookup/template deduction and final AST construction/diagnostics. Candidate construction records conversion sequences and failure reasons; ranking consumes those records to choose a result or diagnose ambiguity/no-viable-function. Builtin operator synthesis integrates language-standard operator rules with Clang extensions for vectors, matrices, `_BitInt`, CUDA, HLSL, Objective-C, AMDGPU, modules, and address spaces.

**Risks / Fragile Areas**

- Candidate indexing is subtle for implicit object arguments, explicit object parameters, reversed operator candidates, address-of overload sets, and template-deduced early conversions.
- Deferred template deduction requires care: some candidates are skipped initially for “perfect candidate” fast paths, but explicit specifiers, conversion templates, constructors, and dependent explicitness can disable that shortcut.
- Builtin operator generation can explode combinatorially; this chunk uses heuristics around volatile/restrict/atomic qualifiers and unique canonical type sets.
- Diagnostics depend on accurate `FailureKind`, conversion slot mapping, parameter ranges, and source locations; mistakes can produce misleading overload notes.
- CUDA, modules, address spaces, Objective-C ARC, HLSL ABI, AMDGPU predicates, and multiversioning add non-standard viability/ranking branches that can interact unexpectedly with standard C++ rules.
- The visible `sameFunctionParameterTypeLists` comparison appears to compare `Mem1` object parameter type with itself in one branch; that may be intentional typo-resistant code elsewhere, but from this chunk alone it is suspicious.

**Study Notes**

Start with `AddOverloadCandidate` / `AddMethodCandidate` to understand how candidates are populated, then read `isBetterOverloadCandidate` to see how those fields are ranked. For operator behavior, follow `AddBuiltinOperatorCandidates` into `BuiltinOperatorOverloadBuilder`. For diagnostics, trace a failure from candidate construction setting `FailureKind` into `DiagnoseBadConversion`, `DiagnoseArityMismatch`, or `DiagnoseBadDeduction`. Converted constant expression handling is relatively separate and is best read as a pipeline: build conversion sequence, apply conversion, finish full-expression, check narrowing, then evaluate constant expression.
