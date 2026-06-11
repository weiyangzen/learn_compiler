## `sources/llvm-project/clang/lib/Sema/SemaTemplateDeduction.cpp`

Partial chunk covers Clang Sema logic for template partial ordering, template-template-parameter specialization checks, and marking which template parameters are used or deducible.

**Purpose**

This code implements parts of C++ template deduction machinery:

- Determines whether one class or variable template partial specialization is more specialized than another.
- Checks whether a partial specialization is more specialized than its primary template.
- Implements template-template-parameter partial ordering rules.
- Traverses types, expressions, template names, and template arguments to mark template parameters that are used, or specifically deducible.

**Important Symbols**

- `isAtLeastAsSpecializedAs(...)`: performs deduction between two template specialization types to decide “at least as specialized as”.
- `getMoreSpecialized(...)`: shared template helper for class and variable template partial specializations, including C++20 constraint tie-breaking.
- `Sema::getMoreSpecializedPartialSpecialization(...)`: overloads for class and variable template partial specializations.
- `Sema::isMoreSpecializedThanPrimary(...)`: overloads for class and variable template partial specializations.
- `Sema::isTemplateTemplateParameterAtLeastAsSpecializedAs(...)`: implements DR 150-style template-template-parameter partial ordering.
- `MarkUsedTemplateParameterVisitor`: AST visitor that records referenced template parameters at a given depth.
- `MarkUsedTemplateParameters(...)`: overloaded static helpers for `Expr`, `QualType`, `TemplateName`, `TemplateArgument`, and `NestedNameSpecifier`.
- `Sema::MarkDeducedTemplateParameters(...)`: marks deducible template parameters from a function template’s parameter types.
- `hasDeducibleTemplateParameters(...)`: checks whether a dependent type mentions any deducible template parameter.

**Dependencies and Integration**

This code is tightly integrated with Clang AST and Sema internals:

- AST types: `TemplateSpecializationType`, `TemplateTypeParmType`, `FunctionProtoType`, `PackExpansionType`, `DependentSizedArrayType`, `HLSLAttributedResourceType`, etc.
- Declarations: `ClassTemplatePartialSpecializationDecl`, `VarTemplatePartialSpecializationDecl`, `TemplateDecl`, `TemplateTemplateParmDecl`, `NonTypeTemplateParmDecl`.
- Deduction infrastructure: `TemplateDeductionInfo`, `DeducedTemplateArgument`, `DeduceTemplateArguments`, `DeduceTemplateArgumentsByTypeMatch`, `FinishTemplateArgumentDeduction`.
- Sema helpers: `SFINAETrap`, `InstantiatingTemplate`, `LocalInstantiationScope`, `CheckTemplateArgumentList`, `TemplateParameterListsAreEqual`, `IsAtLeastAsConstrained`.
- LLVM utilities: `SmallVector`, `SmallBitVector`, `ArrayRef`, `FoldingSetNodeID`.

The specialization comparison path converts class and variable template partial specializations into canonical template specialization types, then performs deduction in both directions. For C++20, if deduction ties, it considers template parameter equivalence, argument-list equality, and associated constraints.

**Notable Behavior**

- `TemplateArgumentListAreEqual` uses `TemplateArgument::Profile` instead of direct structural comparison because dependent expressions are not always handled correctly by canonicalization.
- Variable template partial specializations are compared by pretending they are class template specializations.
- C++20 constraint ordering is only used after deduction succeeds both ways and after template parameter lists and template argument lists are equivalent.
- The code explicitly notes that GCC behavior is matched by not implementing one part of `[temp.func.order]p6.2.1`.
- `OnlyDeduced` mode models non-deduced contexts: dependent template names, pack expansions before the final template argument, certain `decltype`/`typeof`/dependent-name contexts, and non-final function parameter packs are treated specially.
- Several deduction result cases are considered unreachable in specific deduction phases, which means upstream invariants are important.

**Risks**

- Partial ordering logic is fragile because it depends on exact C++ standard wording, defect reports, and implementation compatibility choices.
- The C++20 constraint tie-breaker has multiple early exits; changes to template parameter equivalence or argument profiling can alter overload/partial-specialization selection.
- `MarkUsedTemplateParameters` has many type-class cases. Adding new dependent `Type` subclasses elsewhere requires updating this logic or deductions may silently miss template parameters.
- Comments identify an incomplete FIXME around non-final function parameter packs: the code marks deduced parameters but does not track “never deduced” parameters separately.
- Several paths rely on canonical types, but dependent expressions require profile-based comparison, showing canonicalization alone is insufficient.

**Study Notes**

Read this chunk as three connected mechanisms:

1. Partial-specialization ordering:
   `getMoreSpecialized` calls deduction in both directions, applies trailing-pack tie-breaking, then optionally C++20 constraints.

2. Template-template-parameter ordering:
   `isTemplateTemplateParameterAtLeastAsSpecializedAs` builds injected argument lists, checks argument compatibility, performs deduction, then finishes conversion of deduced arguments.

3. Template-parameter usage marking:
   `MarkUsedTemplateParameters` recursively walks visible AST structures and records template parameter indices in a bit vector, with `OnlyDeduced` determining whether non-deduced contexts are skipped.
