## `sources/llvm-project/clang/lib/Sema/SemaChecking.cpp`

**Purpose:**  
This chunk implements a large part of Clang Sema’s “extra semantic checking” layer, especially checking calls to builtins, fortified libc-like functions, atomics, format strings, OpenCL/HLSL/target builtins, pointer-auth intrinsics, vector/matrix builtins, variadic calls, and call-site attribute diagnostics. It sits after basic type-system enforcement and rewrites/annotates AST nodes when builtin semantics require special argument conversion or result typing.

**Important symbols and behavior:**

- Argument-count helpers: `Sema::checkArgCountAtLeast`, `checkArgCountAtMost`, `checkArgCountRange`, `checkArgCount`.
- Builtin validators include:
  - `BuiltinAnnotation`, `BuiltinMSVCAnnotation`, `BuiltinAddressof`, `BuiltinFunctionStart`.
  - `BuiltinAlignment` for `__builtin_is_aligned`, `align_up`, `align_down`.
  - `BuiltinOverflow` for checked overflow builtins and C23 `ckd_*` macro-sensitive behavior.
  - `BuiltinDumpStruct` plus `BuiltinDumpStructGenerator`, which synthesizes printf-like calls via `PseudoObjectExpr`.
  - Pointer authentication checks: `checkPointerAuthEnabled`, `checkPointerAuthKey`, `checkPointerAuthValue`, `PointerAuthStrip`, `PointerAuthSignOrAuth`, etc.
  - Lifetime/object builtins: `BuiltinLaunder`, `BuiltinIsWithinLifetime`, `BuiltinTriviallyRelocate`.
  - Masked vector memory builtins: `BuiltinMaskedLoad`, `Store`, `Gather`, `Scatter`.
  - Generic bit builtins: `BuiltinBswapg`, `BuiltinBitreverseg`, `BuiltinPopcountg`, `BuiltinCountZeroBitsGeneric`, `BuiltinStdCBuiltin`, `BuiltinRotateGeneric`.
- Central dispatcher: `Sema::CheckBuiltinFunctionCall`, a large `switch` over `BuiltinID`, delegates to builtin-specific validators and target-specific Sema modules.
- Target-specific integration: `Sema::CheckTSBuiltinFunctionCall` dispatches by `llvm::Triple::ArchType` to `SemaARM`, `SemaX86`, `SemaRISCV`, `SemaOpenCL`, `SemaAMDGPU`, `SemaNVPTX`, etc.
- Call-site checks:
  - `Sema::checkCall`, `CheckFunctionCall`, `CheckPointerCall`, `CheckOtherCall`.
  - Format checking via `FormatAttr`, `FormatMatchesAttr`, and `CheckedVarArgs`.
  - Non-null diagnostics via `CheckNonNullExpr`, `CheckNonNullArgument`, `CheckNonNullArguments`.
  - Alignment checks via `CheckArgAlignment`.
  - Lifetime capture attributes via `checkLifetimeCaptureBy`.
- Atomic handling:
  - `Sema::BuildAtomicExpr` maps C11/OpenCL/HIP/GNU/scoped atomic APIs into `AtomicExpr`.
  - Validates pointer types, atomic object types, memory order constants, sync scopes, constness, ARC ownership, address-discriminated pointer-auth qualifiers, and unsupported `_BitInt`.
  - `BuiltinAtomicOverloaded` handles legacy `__sync_*` overload selection by pointee size.
  - HIP atomics emit deprecation diagnostics and possible fix-its via `DiagnoseDeprecatedHIPAtomic`.
- Fortify diagnostics:
  - `Sema::checkFortifiedBuiltinMemoryFunction` estimates source/destination sizes for libc memory/string functions and emits overflow/truncation warnings.
  - Uses `DiagnoseAsBuiltinAttr`, `PassObjectSizeAttr`, object-size evaluation, string-length evaluation, and format-string parsing.
- Format-string infrastructure visible at the end:
  - `ScanfDiagnosticFormatHandler`, `EstimateSizeFormatHandler`, `ProcessFormatStringLiteral`.
  - `FormatStringLiteral` supports offsetted string literals.
  - The chunk ends inside `checkFormatStringExpr`, so the format checker implementation is incomplete in this view.

**Dependencies:**  
This file is deeply coupled to Clang AST, Sema, diagnostics, target info, builtin metadata, and format-string analyzers. It includes many architecture-specific Sema headers (`SemaARM`, `SemaX86`, `SemaRISCV`, etc.), AST nodes (`CallExpr`, `StringLiteral`, `AtomicExpr`, `PseudoObjectExpr`), type utilities, `TargetInfo`, `llvm::Triple`, `llvm::APSInt`, `APFloat`, and generated builtin definitions via `clang/Basic/Builtins.inc`.

**Integration role:**  
This is a central semantic gate for calls after parsing and overload/type formation. It validates language and target rules that cannot be expressed by ordinary function prototypes, mutates `CallExpr` arguments after implicit conversions, sets builtin result types, creates specialized AST nodes such as `AtomicExpr`, `ShuffleVectorExpr`, `ConvertVectorExpr`, and emits diagnostics that later stages rely on instead of rediscovering invalid constructs.

**Risks and sharp edges:**

- The dispatcher is large and order-sensitive; adding a builtin in the wrong branch can skip target checks or apply generic checking incorrectly.
- Many checks intentionally defer for dependent expressions; template instantiation behavior must be considered when changing diagnostics.
- Several routines mutate the AST in place, so failed checks after partial mutation can create subtle downstream assumptions.
- Fortify and format-size estimates are conservative and depend on constant evaluation; diagnostics can change with small shifts in constant folding.
- Atomic handling has many API families with different argument ordering and type rules; regressions could affect ABI lowering or emitted IR shape.
- Target-specific builtin IDs overlap, so `CheckTSBuiltinFunctionCall` deliberately dispatches only for the active target or auxiliary target.

**Study notes:**

- Start with `Sema::CheckBuiltinFunctionCall`; most helper functions exist to serve one or more cases in that switch.
- For ABI/binary-tooling relevance, focus on atomics, pointer authentication, varargs/`va_start`, target builtins, SME diagnostics, object format checks, and memory/string builtin fortify behavior.
- For diagnostics behavior, track whether helpers return `true` for error, `ExprError()` for invalid expression, or the rewritten expression result.
- For AST rewriting patterns, compare `BuiltinShuffleVector`, `BuiltinDumpStruct`, `BuildAtomicExpr`, and `BuiltinInvoke`; each replaces ordinary calls with more semantic AST forms.
