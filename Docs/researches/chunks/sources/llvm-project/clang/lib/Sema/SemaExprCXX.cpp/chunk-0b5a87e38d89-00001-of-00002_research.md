## `sources/llvm-project/clang/lib/Sema/SemaExprCXX.cpp`

**Purpose:** This chunk implements a large part of Clang’s semantic analysis for C++ expressions. The visible code covers constructor/destructor name lookup, `typeid`, `__uuidof`, `throw`, `this`, functional-style construction, `new`/`delete`, allocation/deallocation overload resolution, conditional expressions, pointer-to-member operators, and implicit conversion application.

**Important symbols and behavior:**
- `Sema::getConstructorName`, `getDestructorName`, `getDestructorTypeForDecltype`: resolve special member names, including dependent contexts, qualified destructor lookup, pseudo-destructor/member-access cases, diagnostics, and extension compatibility paths.
- `Sema::ActOnCXXTypeid` / `BuildCXXTypeId`: validates RTTI availability, `std::type_info`, complete class types, polymorphic glvalue evaluation, VTable marking, and side-effect diagnostics.
- `Sema::ActOnCXXUuidof` / `BuildCXXUuidof`: Microsoft `__uuidof` support; extracts `UuidAttr` from records and template arguments, handles null pointer GUID.
- `Sema::ActOnCXXThrow`, `BuildCXXThrow`, `CheckCXXThrowOperand`: validates exception operands, performs move/copy initialization, checks incomplete/abstract/sizeless/WebAssembly types, marks destructors/vtables/copy ctors, and handles ABI-specific exception metadata/alignment.
- `getCurrentThisType`, `CheckCXXThisCapture`, `ActOnCXXThis`, `MarkThisReferenced`: computes `this` type, including lambda capture rules, explicit object member functions, HLSL differences, and dependent lambda cases.
- `BuildCXXTypeConstructExpr`: handles functional-style construction, CTAD/`auto` deduction, dependent unresolved constructs, value/list/direct initialization, `void{}` handling, HLSL constructor quirks.
- Allocation/deallocation core:
  - `ActOnCXXNew`, `BuildCXXNew`, `FindAllocationFunctions`
  - `DeclareGlobalNewDelete`, `DeclareGlobalAllocationFunction`
  - `FindUsualDeallocationFunction`, `FindDeallocationFunction`
  - helpers such as `UsualDeallocFnInfo`, `resolveAllocationOverload`, `resolveDeallocationOverload`
  These implement standard and extension semantics for `operator new/delete`, array sizes, placement forms, aligned/sized/type-aware allocation, CUDA preferences, OpenCL restrictions, MSVC/Itanium ABI behavior, global implicit declarations, and cleanup delete matching.
- `MismatchingNewDeleteDetector`: local analysis for warnings when `new`/`delete` array forms mismatch, including deferred member-initializer analysis.
- `ActOnCXXDelete`: validates delete operand conversions, pointee completeness, destructor access/use, virtual destructor warnings, array delete sizing, global/class deallocation lookup, and mismatch diagnostics.
- `BuiltinOperatorNewDeleteOverloaded`: resolves `__builtin_operator_new/delete` to usual replaceable global allocation functions.
- `CheckCXXBooleanCondition`, `CheckConditionVariable`: condition-variable and bool conversion checking, including `if constexpr`.
- `PerformImplicitConversion`: applies standard and user-defined conversion sequences, including atomic conversions, overload resolution of function references, pointer/member-pointer conversions, vector/matrix/HLSL conversions, ObjC ARC checks, fixed-point, complex, boolean, qualification, and nullable diagnostics.
- `CheckPointerToMemberOperands`, `CXXCheckConditionalOperands`, `FindCompositePointerType`: validates `.*`/`->*`, C++ conditional operator rules, vector conditional extension, class unification, composite pointer/member-pointer type formation. The chunk ends mid-implementation of `FindCompositePointerType`.

**Dependencies and integration:**
- Uses Clang AST/Sema infrastructure heavily: `ASTContext`, `QualType`, `Expr`, `Decl`, `LookupResult`, `InitializationSequence`, `InitializedEntity`, `OverloadCandidateSet`, `CXXRecordDecl`, `CXXMethodDecl`, `CXXNewExpr`, `CXXDeleteExpr`, diagnostics, fix-its, and source ranges.
- Integrates target/language-specific subsystems: CUDA (`SemaCUDA`), HLSL, OpenMP/OpenACC, ObjC ARC, PPC MMA, WebAssembly reference/table types, Microsoft and Itanium C++ ABIs.
- Allocation logic feeds later CodeGen/ABI behavior by marking selected allocation/deallocation functions, constructors, destructors, vtables, vector deleting destructors, and exception copy constructors as referenced.
- Diagnostics are central: many paths both enforce standard rules and preserve compatibility with MSVC/GCC/older Clang via extensions or warnings.

**Configuration-sensitive behavior:**
- Language options materially alter semantics: `CPlusPlus11/14/17/20/23/26`, `RTTI`, `RTTIData`, `Exceptions`, `CUDA`, `OpenCLCPlusPlus`, `ObjCAutoRefCount`, `HLSL`, `AlignedAllocation`, `SizedDeallocation`, `AssumeNothrowExceptionDtor`, `MSVCCompat`, modules, and global allocation visibility.
- ABI/target checks affect exception object alignment, catchable-type metadata, vector deleting destructors, SPIR-V CUDA host calling convention, and OpenMP GPU throw behavior.

**Risks and maintenance notes:**
- `new`/`delete` overload resolution is high-risk: it mutates implicit parameter flags, has type-aware/aligned/sized fallback rules, CUDA filtering, placement cleanup matching, and ABI-specific diagnostics.
- Destructor lookup intentionally accepts non-standard cases for compatibility; changes here can alter longstanding diagnostics and accepted code.
- Lambda `this` handling spans `FunctionScopes` and `DeclContext`; generic lambda instantiation paths are subtle and easy to regress.
- Conversion code is broad and shared; changes to `PerformImplicitConversion` can affect overload resolution, diagnostics, AST shape, CodeGen expectations, and non-C++ language extensions.
- Several comments flag unresolved standard defects or FIXME areas, especially destructor lookup, array new constant folding, delete completeness with modules, and conditional/reference compatibility.

**Study notes:**
- Read this file as semantic “policy” code: it decides whether syntax is valid, which declarations are selected, which implicit AST nodes are inserted, and which functions must be marked used.
- For allocation work, trace `ActOnCXXNew` → `BuildCXXNew` → `FindAllocationFunctions` → overload/deallocation helpers, then compare with `ActOnCXXDelete`.
- For conversion behavior, distinguish conversion *ranking* elsewhere from conversion *application* here in `PerformImplicitConversion`.
- The visible chunk is partial; `FindCompositePointerType` continues beyond the provided text, so composite pointer behavior is only partially visible here.
