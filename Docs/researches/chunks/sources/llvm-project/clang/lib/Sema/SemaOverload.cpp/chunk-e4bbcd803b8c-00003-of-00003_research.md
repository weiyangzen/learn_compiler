## `sources/llvm-project/clang/lib/Sema/SemaOverload.cpp`

This chunk covers overload-resolution diagnostics, address-of-overload resolution, overloaded call/operator construction, and AST fix-up once a winning overload has been selected. It is part of Clang Sema’s C++ semantic analysis path for calls, operators, function references, templates, CUDA/HIP overload constraints, and recovery diagnostics.

Important symbols and flows:

- `NoteFunctionCandidate`, `NoteSurrogateCandidate`, `NoteBuiltinOperatorCandidate`, `NoteAmbiguousUserConversions`: emit candidate notes after overload failure or ambiguity.
- `CompareOverloadCandidatesForDisplay`: imposes a diagnostic display order over viable and non-viable candidates, ranking arity failures, bad conversions, deduction failures, and source locations.
- `CompleteNonViableCandidate` and `OverloadCandidateSet::CompleteCandidates`: fill in missing conversion info for failed candidates so diagnostics and fix-its can be more useful.
- `OverloadCandidateSet::NoteCandidates`: emits the primary diagnostic plus sorted candidate notes, with special handling for CUDA deferred diagnostics and WebAssembly table arguments.
- `TemplateSpecCandidateSet`: stores and diagnoses failed template specialization deduction candidates.
- `AddressOfFunctionResolver`: central helper for resolving overloaded function names against a target function, function pointer, reference, or member pointer type.
- `Sema::ResolveAddressOfOverloadedFunction`, `resolveAddressOfSingleOverloadCandidate`, `ResolveSingleFunctionTemplateSpecialization`: resolve overload expressions outside ordinary call syntax.
- `AddOverloadedCallCandidate(s)`, `buildOverloadedCallSet`, `FinishOverloadedCallExpr`, `BuildOverloadedCallExpr`: build and resolve ordinary overloaded function calls.
- `CreateOverloadedUnaryOp`, `CreateOverloadedBinOp`, `CreateOverloadedArraySubscriptExpr`, `BuildOverloadedArrowExpr`: resolve overloaded operators and fall back to builtin operators where appropriate.
- `BuildCallToMemberFunction`, `BuildCallToObjectOfClassType`, `BuildCXXMemberCallExpr`: build member calls, object calls via `operator()`, and surrogate calls through conversion-to-function-pointer.
- `FixOverloadedFunctionReference`: rewrites unresolved overload AST nodes into concrete `DeclRefExpr`, `MemberExpr`, address-of expressions, or preserved wrappers.
- `shouldEnforceArgLimit`, `DiagnoseUseOfDeletedFunction`: small helpers for partial overloading and deleted-call diagnostics.

Key dependencies visible in this chunk include Clang AST/Sema types such as `FunctionDecl`, `CXXMethodDecl`, `CXXConversionDecl`, `CXXDeductionGuideDecl`, `OverloadCandidateSet`, `ImplicitConversionSequence`, `TemplateDeductionInfo`, `LookupResult`, `UnresolvedLookupExpr`, `UnresolvedMemberExpr`, and expression nodes like `CallExpr`, `CXXOperatorCallExpr`, `CXXMemberCallExpr`, `PseudoObjectExpr`, and `RecoveryExpr`. LLVM utilities used include `SmallVector`, `ArrayRef`, `stable_sort`, `sort`, `scope_exit`, `raw_string_ostream`, and `llvm_unreachable`.

Integration role:

This code sits between name lookup/template deduction and final AST construction. It takes unresolved lookup results, constructs overload candidate sets, performs viability/best-candidate selection, diagnoses failures, applies implicit conversions, enforces access/use/deleted/availability checks, and returns concrete call/operator expressions. It also integrates language-mode-specific behavior for CUDA/HIP target preference and diagnostic deferral, C++20 rewritten operators, C++23 address-of-call member rules, MSVC delayed dependent lookup recovery, ObjC ARC writeback conversion, WebAssembly table diagnostics suppression, and comparison-category synthesis for defaulted `<=>`.

Risks and sharp edges:

- Diagnostic ordering is hand-ranked; changes to `CompareOverloadCandidatesForDisplay` can alter user-visible diagnostics and tests.
- `CompleteNonViableCandidate` reconstructs conversions after failure and must keep argument, parameter, object-argument, surrogate, builtin, and reversed-operator indexing aligned.
- Address-of-overload logic has many special cases: explicit object members, static vs non-static members, pointer-to-member form, CUDA preference, multiversion functions, enable-if, constraints, and placeholder return type completion.
- Rewritten operator handling is subtle, especially reversed candidates, `operator==` returning non-bool, and `<=>` rewrites through recursive `CreateOverloadedBinOp`.
- Recovery paths intentionally build `RecoveryExpr` or dependent calls in some cases; changing these can affect downstream diagnostics and template instantiation behavior.
- Several paths emit diagnostics before returning an AST node anyway, notably deleted calls, so callers must not assume diagnostics imply no expression.
- The chunk contains spelling-sensitive diagnostic behavior and comments documenting standard rules; test impact is likely broad.

Study notes:

Read this chunk as three layers: candidate diagnostics, overload resolution entry points, and expression construction after selection. Track how `OverloadCandidateSet` flows through `Add*Candidate`, `BestViableFunction`, `NoteCandidates`, and final AST creation. Pay close attention to whether a candidate is a real function, surrogate, builtin, member function, explicit-object member, template specialization, rewritten operator, or CUDA-filtered candidate, because most branches exist to preserve that distinction.
