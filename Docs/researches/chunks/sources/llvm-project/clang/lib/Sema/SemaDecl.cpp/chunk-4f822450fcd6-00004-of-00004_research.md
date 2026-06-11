## `sources/llvm-project/clang/lib/Sema/SemaDecl.cpp`

Partial chunk covering Clang semantic analysis for record fields, enum constants/bodies, pragmas, top-level statements, and function emission decisions.

**Purpose:**  
This section implements Sema actions that finalize fields in records/Objective-C containers, validate C/C++/ObjC layout rules, compute C++ special member eligibility, process enum constants and enum bodies, handle selected pragmas, and decide whether functions are emitted for CUDA/OpenMP/SYCL/device contexts.

**Important symbols/configuration:**

- `Sema::CheckNontrivialField`: rejects or warns on non-trivial union/anonymous-struct members, with special Objective-C++ ARC system-header handling.
- `Sema::ActOnFields`: central record/ivar finalization path. Validates field completeness, flexible array members, ObjC object fields, ARC/GC ownership, volatile/object-member flags, C triviality flags, MS bitfield packing warnings, C++ final overriders, implicit members, selected destructor, eligible special members, randomize-layout, alignment attributes, and zero-size aggregate diagnostics.
- `ComputeSelectedDestructor`: performs overload resolution among prospective destructors and stores the selected destructor on `CXXRecordDecl`.
- `SetEligibleMethods` / `ComputeSpecialMemberFunctionsEligiblity`: evaluates constrained special member functions and marks eligible constructors/assignment operators.
- `Sema::EntirelyFunctionPointers`: detects structs composed entirely of function pointers or nested such structs, used for automatic randstruct layout randomization.
- `Sema::CheckEnumConstant`: validates and types enumerator initializers, handles fixed underlying types, C/C++ differences, C23 enum extensions, overflow, and implicit enumerator increments.
- `Sema::ActOnEnumConstant`: creates enum constants, checks redeclarations/shadowing, applies attributes/API notes, and pushes constants into scope.
- `Sema::ActOnEnumBody`: computes enum underlying/promotion types, retargets enumerator types/values, completes the enum, checks duplicate enum values, suspicious comparison typos, closed-flag enum validity, and alignas underalignment.
- `CheckForDuplicateEnumValues`: warns when implicit enum values duplicate earlier values, with exemptions for explicit aliases and simple `prev +/- 1` patterns.
- `CheckForComparisonInEnumInitializer`: warns on likely typo patterns such as `1 < X` amid bitwise enum initializers, suggesting `<<` or `>>`.
- `Sema::IsValueInFlagEnum`: caches flag bits for closed flag enums and validates bitmask-compatible values.
- `ActOnPragmaRedefineExtname`, `ActOnPragmaWeakID`, `ActOnPragmaWeakAlias`: attach or defer ABI/linkage-relevant attributes from pragmas.
- `Sema::getEmissionStatus`: classifies functions as emitted, discarded, template-discarded, CUDA-discarded, or OpenMP-discarded based on language/device mode and linkage.
- `Sema::isRedefinitionAllowedFor`: module-aware visible-definition check for redefinition handling.

**Dependencies and integration role:**  
This code sits deep in Clang’s semantic pipeline and depends heavily on AST node types (`RecordDecl`, `CXXRecordDecl`, `FieldDecl`, `EnumDecl`, `EnumConstantDecl`, `FunctionDecl`), `ASTContext`, diagnostics, target info, language options, attribute processing, Objective-C/CUDA/OpenMP/SYCL helpers, overload resolution, constraint checking, and ABI/layout state. It bridges parser actions into finalized AST declarations and records semantic facts later used by layout, code generation, diagnostics, module visibility, and device compilation.

**Risks and edge cases:**

- `ActOnFields` is high-risk because it mutates many record properties after field validation; ordering matters for layout, attributes, destructor deletion, randomization, and diagnostics.
- Flexible array handling has many dialect-specific branches: C99/C23, GNU/MS extensions, unions, virtual bases, nested flexible-array-containing records, ObjC ivars, and non-trivial destructors.
- C++ special member eligibility depends on constraints and “more constrained” comparison; template instantiation and constrained overload behavior are subtle.
- Destructor selection has recovery behavior after ambiguity/no viable destructor by selecting the first candidate to keep later compiler phases moving.
- Enum typing is dialect-sensitive: fixed underlying types, C++ enumerator typing, C23 member typing, int representability, overflow promotion, and target integer widths all affect ABI-visible results.
- `getEmissionStatus` is sensitive to CUDA/OpenMP/SYCL compilation mode and external linkage; mistakes can cause missing or extra device/host symbols.
- Randstruct auto-randomization depends on recognizing “entirely function pointer” structs and avoiding explicit `no_randomize_layout`.

**Study notes:**

- Treat `ActOnFields` as the main record-completion checkpoint: most record-level semantic flags are finalized here.
- For ABI behavior, focus on flexible arrays, enum underlying type selection, record argument-passing restrictions, pragma weak/extname attributes, and device function emission.
- For C++20 constraints behavior, study `AreSpecialMemberFunctionsSameKind` and `SetEligibleMethods`.
- For diagnostics behavior, note that many checks intentionally downgrade to warnings/extensions depending on `LangOpts`, target triple, system headers, or compatibility modes.
