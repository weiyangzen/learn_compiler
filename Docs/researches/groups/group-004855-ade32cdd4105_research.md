## `sources/llvm-project/clang/lib/Basic/Targets/SystemZ.cpp`
- Purpose: Implements `SystemZTargetInfo` runtime behavior for Clang’s SystemZ target: builtin registration, asm constraint validation, CPU/ISA revision mapping, feature queries, minimum global alignment, and predefined macros.
- Important symbols/configuration: `BuiltinInfos` / `PrefixedBuiltinInfos` come from `BuiltinsSystemZ.inc`; `GCCRegNames` and `GCCAddlRegNames` define user-visible register spellings; `ISARevisions` maps both `archN` and marketing names like `z15`/`z17`; `validateAsmConstraint` supports register, immediate, memory, and `@cc` flag-output constraints.
- Dependencies/integration: Bridges target state from `SystemZ.h` into frontend-visible behavior via `MacroBuilder`, `TargetBuiltins`, and `TargetInfo` hooks. `getTargetBuiltins()` exposes both unprefixed and `__builtin_s390_` prefixed builtin namespaces.
- Risks/study notes: Macro emission depends on feature booleans populated elsewhere (`HasTransactionalExecution`, `HasVector`, `Opts.ZVector`); `__TARGET_LIB__` formatting is z/OS-version-sensitive; asm constraint parsing has several target-specific 2-letter forms (`ZQ`/`ZR`/`ZS`/`ZT`) worth tracing alongside backend expectations.

## `sources/llvm-project/clang/lib/Basic/Targets/SystemZ.h`
- Purpose: Declares `SystemZTargetInfo` and encodes SystemZ/zOS ABI, data layout, feature, calling convention, and address-space behavior.
- Important symbols/configuration: `ZOSAddressMap` gives special meaning to `ptr32_uptr`; constructor sets 64-bit pointer model, 128-bit long double, z/OS-specific TLS/vector alignment behavior, and half-type handling; `initFeatureMap` derives frontend features from ISA revision; `handleTargetFeatures` translates `+transactional-execution`, `+vector`, `+soft-float`, `+unaligned-symbols` into booleans.
- Dependencies/integration: Overrides many `TargetInfo` hooks used by semantic analysis and codegen, including CPU validation, asm constraint conversion, ABI string selection (`"vector"`), address-space-sensitive pointer width, EH register mapping, and interference sizes.
- Risks/study notes: `HasVector &= !SoftFloat` silently disables vector ABI under soft-float; `MaxVectorAlign` comment notes an intentional mismatch between `DataLayout` and frontend alignment policy; z/OS pointer width changes by language address space, so pointer-size bugs can hide in addrspace-sensitive paths.

## `sources/llvm-project/clang/lib/Basic/Targets/TCE.cpp`
- Purpose: Emits target preprocessor defines for the TCE family (`tce`, `tcele`, `tcele64`).
- Important symbols/configuration: `TCETargetInfo::getTargetDefines`, `TCELETargetInfo::getTargetDefines`, and `TCELE64TargetInfo::getTargetDefines` differ only in the macro sets they expose.
- Dependencies/integration: Uses `DefineStd` and `MacroBuilder`; this is the frontend-facing target-identification layer for code compiled to TCE LLVM bitcode.
- Risks/study notes: No feature gating or ABI negotiation here; behavior is intentionally macro-only, so target differentiation relies heavily on the declarations in `TCE.h`.

## `sources/llvm-project/clang/lib/Basic/Targets/TCE.h`
- Purpose: Declares TCE target variants and encodes their ABI/data-layout model for a bitcode-oriented target rather than native object emission.
- Important symbols/configuration: `TCEOpenCLAddrSpaceMap` is the notable target-specific configuration; `TCETargetInfo` sets 32-bit integer/pointer/float model and an explicit big-endian `DataLayout`; `TCELETargetInfo` flips endian to little; `TCELE64TargetInfo` upgrades pointer/`long`/`double` widths to 64-bit and switches to IEEE double formats.
- Dependencies/integration: Hooks into Clang `TargetInfo` for macros, OpenCL addrspace mangling, builtin va_list kind, asm constraints, and generic register-name acceptance.
- Risks/study notes: Comment explicitly says llvm/clang are not used to emit native binaries here; `validateAsmConstraint` and `isValidGCCRegisterName` are permissive, so frontend validation is intentionally weak; explicit data-layout strings are central and should be studied first for ABI questions.

## `sources/llvm-project/clang/lib/Basic/Targets/VE.cpp`
- Purpose: Implements VE target predefined macros and builtin registration.
- Important symbols/configuration: Builtin tables are generated from `BuiltinsVE.def`; `getTargetDefines` emits `__ve`, `__ve__`, `__NEC__`, and GCC CAS capability macros.
- Dependencies/integration: Connects `VETargetInfo` to Clang builtin infrastructure via `Builtin::MakeInfos` and `TargetBuiltins`.
- Risks/study notes: Several FIXME comments note missing macro emission for fast-math/optimization/vectorization state; builtin coverage is table-driven, so the `.def` file is the next place to inspect.

## `sources/llvm-project/clang/lib/Basic/Targets/VE.h`
- Purpose: Declares VE target properties, register names/aliases, calling convention acceptance, and asm constraint handling.
- Important symbols/configuration: Constructor sets 64-bit scalar model with 128-bit long double, `RegParmMax = 8`, unaligned access, and `VoidPtrBuiltinVaList`; `getGCCRegNames()` lists `sx0`-`sx63`; aliases map shorter ABI names like `sp`, `fp`, `lr`, `tp`; only asm constraint `'v'` is accepted.
- Dependencies/integration: Supplies frontend target metadata consumed by semantic checking, asm parsing, and builtin lowering.
- Risks/study notes: `NoAsmVariants = true` and minimal constraint support mean inline asm behavior is intentionally narrow; `allowsLargerPreferedTypeAlignment() == false` can matter for aggregate layout portability.

## `sources/llvm-project/clang/lib/Basic/Targets/WebAssembly.cpp`
- Purpose: Implements WebAssembly target feature plumbing: builtin registration, ABI selection, CPU validation, macro emission, feature implication handling, and language-option adjustment.
- Important symbols/configuration: `ValidCPUNames` is a small fixed list (`mvp`, `generic`, `lime1`, `bleeding-edge`); `hasFeature()` exposes a large boolean surface; `initFeatureMap()` seeds CPU defaults; `handleTargetFeatures()` parses `+/-feature` strings and enforces implications like `gc -> reference-types`, `bulk-memory -> bulk-memory-opt`, `reference-types -> call-indirect-overlong`.
- Dependencies/integration: Uses `TargetInfo` feature hooks, `MacroBuilder`, diagnostics, and `BuiltinsWebAssembly.def`; `adjust()` disables thread-related language options if atomics or bulk-memory support is unavailable.
- Risks/study notes: Feature interactions are policy-heavy and frontend-visible; `SIMDLevel` is ordered and manipulated separately from booleans; comments note some features intentionally have no predefined macro, so macro presence is not a full feature oracle.

## `sources/llvm-project/clang/lib/Basic/Targets/WebAssembly.h`
- Purpose: Declares WebAssembly target state and ABI/data-layout conventions for wasm32/wasm64.
- Important symbols/configuration: `WebAssemblyAddrSpaceMap` reserves dummy `wasm_funcref = 20`; feature state is stored in many booleans plus `SIMDLevel`; constructor sets quad `long double`, 128-bit preferred alignment, unaligned access, and WALI-specific `long`/`size_t` handling.
- Dependencies/integration: Overrides feature parsing, ABI getters/setters, builtin lookup, integer type selection for 64-bit typedef families, calling convention checks, and frontend `adjust()`.
- Risks/study notes: `setABI()` only accepts `"mvp"` and `"experimental-mv"`; `useFP16ConversionIntrinsics()` flips based on real FP16 support; wasm32 vs wasm64 mainly diverge in subclass constructors, so cross-check data layout and type widths there.

## `sources/llvm-project/clang/lib/Basic/Targets/X86.cpp`
- Purpose: Main implementation of x86/x86_64 target feature handling, builtin registration, asm constraints, macro emission, CPU list handling, FMV priority, and cache-line metadata.
- Important symbols/configuration: Builtins are split into common x86 and x86_64 shards from generated `.inc` files; `GCCRegNames` and `AddlRegNames` enumerate the large register namespace including APX-era `r16`-`r31`; `initFeatureMap()` seeds CPU-implied features and special aliases like `general-regs-only`; `handleTargetFeatures()` maps a very large feature set into booleans/SSE/XOP levels.
- Dependencies/integration: Heavily depends on `llvm::X86TargetParser` for CPU parsing, implied features, FMV dispatch, and feature priorities; provides frontend-visible macros, asm validation, builtin exposure, and ABI selection for the rest of Clang.
- Risks/study notes: Feature implication is split across LLVM parser logic, `initFeatureMap()`, and local post-processing, so behavior is easy to misread if only one layer is inspected; asm constraint handling is complex and width-sensitive; many newer features are purely macro/boolean plumbed here, so backend support must not be assumed from this file alone.

## `sources/llvm-project/clang/lib/Basic/Targets/X86.h`
- Purpose: Declares the x86 target hierarchy, feature state, calling convention rules, address spaces, platform-specific subclasses, and many ABI/type-layout overrides.
- Important symbols/configuration: `X86AddrSpaceMap` includes language-visible 32/64-bit pointer addrspaces (`270`-`272`); `X86TargetInfo` stores the large feature boolean set plus `SSELevel`, `XOPLevel`, `CPU`, and `FPMath`; `X86_32TargetInfo` and `X86_64TargetInfo` establish distinct data models and atomic widths; many OS/ABI subclasses patch `long double`, wchar, layout, or calling conventions.
- Dependencies/integration: This is the central contract for x86 frontend target behavior across parsing, semantic analysis, preprocessor macro emission, inline asm validation, OpenCL address spaces, and EH lowering.
- Risks/study notes: Much target behavior is encoded in subclass constructors rather than helper functions, so ABI differences are distributed across many classes; register reservation validation uses feature-map lookups such as `reserve-r8`; `adjust()` uses `Opts.OpenCL`, making some behavior language-mode-sensitive.

## `sources/llvm-project/clang/lib/Basic/Targets/XCore.cpp`
- Purpose: Implements XCore preprocessor defines and builtin-table exposure.
- Important symbols/configuration: `getTargetDefines()` emits `__xcore__` and `__XS1B__`; builtins are generated from `BuiltinsXCore.def`.
- Dependencies/integration: Small adapter between `XCoreTargetInfo` and Clang macro/builtin infrastructure.
- Risks/study notes: No feature parsing or asm support lives here; target behavior is mostly fixed by the declaration-side defaults in `XCore.h`.

## `sources/llvm-project/clang/lib/Basic/Targets/XCore.h`
- Purpose: Declares XCore target ABI/layout choices, register set, EH register mapping, and minimal asm policy.
- Important symbols/configuration: Constructor sets 32-bit-ish alignment model, unsigned-char `wchar_t`, zero-length bitfield alignment behavior, and `VoidPtrBuiltinVaList`; register names are `r0`-`r11`, `cp`, `dp`, `sp`, `lr`; inline asm constraints are rejected.
- Dependencies/integration: Provides target metadata to parsing/semantics/codegen via `TargetInfo`.
- Risks/study notes: `NoAsmVariants = true` plus `validateAsmConstraint=false` makes inline asm essentially unsupported from the frontend’s perspective; `allowsLargerPreferedTypeAlignment() == false` is another layout-relevant knob.

## `sources/llvm-project/clang/lib/Basic/Targets/Xtensa.cpp`
- Purpose: Emits Xtensa target predefined macros.
- Important symbols/configuration: Defines generic target macros (`__xtensa__`, `__XTENSA__`), endian-selection macros, and a few fixed core capability macros (`__XCHAL_HAVE_ABS`, `__XCHAL_HAVE_ADDX`, `__XCHAL_HAVE_L32R`).
- Dependencies/integration: Pure `MacroBuilder` implementation for `XtensaTargetInfo`.
- Risks/study notes: Macros are hardcoded and do not vary by `CPU`; the file reflects the comment in the header that big-endian is not really supported yet.

## `sources/llvm-project/clang/lib/Basic/Targets/Xtensa.h`
- Purpose: Declares Xtensa target layout, register names, builtin va_list model, CPU validation, and limited asm constraint support.
- Important symbols/configuration: Constructor forces little-endian for now, uses 64-bit alignment for `long long`/`double`, sets 32-bit atomic width limits, and chooses `XtensaABIBuiltinVaList`; only asm constraint `'a'` is accepted; CPU validation only recognizes `"generic"`.
- Dependencies/integration: Feeds semantic/codegen decisions through `TargetInfo`; includes builtin/target-builtins headers even though `getTargetBuiltins()` returns empty.
- Risks/study notes: CPU handling is intentionally skeletal; comment/code mismatch potential exists because `CPU` is stored but not otherwise used in visible code; target capability macros in `.cpp` are not data-driven from feature state.

## `sources/llvm-project/clang/lib/Basic/TokenKinds.cpp`
- Purpose: Implements token-name/spelling lookup helpers and annotation classification for Clang token enums.
- Important symbols/configuration: `TokNames[]` and all switch bodies are generated from `TokenKinds.def`; APIs include `getTokenName`, punctuator/keyword spelling queries, ObjC/PP keyword spellings, `isAnnotation`, and `isPragmaAnnotation`.
- Dependencies/integration: Fundamental lexer/parser utility layer shared broadly across frontend components; depends on `TokenKinds.def` being the single source of truth.
- Risks/study notes: Array indexing relies on enum ordering and `tok::NUM_TOKENS`; `llvm_unreachable` on invalid `TokenKind` means callers must validate externally.

## `sources/llvm-project/clang/lib/Basic/TypeTraits.cpp`
- Purpose: Provides lookup tables for C/C++ type trait names, spellings, and arities derived from token definitions.
- Important symbols/configuration: Static constexpr arrays for `TypeTrait`, `ArrayTypeTrait`, and `UnaryExprOrTypeTrait`; `getTraitSpelling(TypeTrait)` special-cases internal-only `BTT_IsDeducible`; `getTypeTraitArity()` exposes fixed arity metadata.
- Dependencies/integration: Reuses `TokenKinds.def` as the trait metadata source; these helpers support parsing, diagnostics, and AST presentation.
- Risks/study notes: Hidden internal trait behavior is subtle: the token spelling is intentionally empty, but this helper returns `"__is_deducible"` for non-parser consumers; enum validity is enforced only by `assert`.

## `sources/llvm-project/clang/lib/Basic/Version.cpp`
- Purpose: Builds user-visible Clang/LLVM repository and version strings from compile-time configuration macros and generated VCS metadata.
- Important symbols/configuration: `getClangRepositoryPath`, `getLLVMRepositoryPath`, revision/vendor helpers, `getClangFullRepositoryVersion`, `getClangToolFullVersion`, and `getClangFullCPPVersion`; `VCSVersion.inc` provides revision-related defines.
- Dependencies/integration: Depends on `clang/Config/config.h` and generated version defines; feeds driver output and predefined `__VERSION__`-style strings.
- Risks/study notes: Output varies substantially with build-time macro definitions; dual-repository formatting is handled explicitly when LLVM revision differs from Clang revision.

## `sources/llvm-project/clang/lib/Basic/Warnings.cpp`
- Purpose: Central handler for warning/remark command-line options, including `-W*`, `-Werror*`, `-Wfatal-errors*`, `-R*`, pedantic modes, and suppression-mapping files.
- Important symbols/configuration: `ProcessWarningOptions()` performs a two-pass parse so “last option wins” while still diagnosing unknown groups; special cases include `system-headers`, `everything`, `error`, `fatal-errors`, and remark handling; `EmitUnknownDiagWarning()` uses `DiagnosticIDs::getNearestOption`.
- Dependencies/integration: Drives `DiagnosticsEngine` state using `DiagnosticOptions`, `DiagnosticIDs`, and VFS-backed suppression mapping file loading.
- Risks/study notes: Two-pass behavior is the key semantic detail; unknown-option reporting is intentionally delayed until after final mapping; deprecated GCC-compatible `-Werror-implicit-function-declaration` is handled specially.

## `sources/llvm-project/clang/lib/Basic/XRayInstr.cpp`
- Purpose: Parses and serializes XRay instrumentation attribute/value sets.
- Important symbols/configuration: `parseXRayInstrValue()` maps strings like `all`, `custom`, `function-entry`, `typed`, `none` to bitmask enums; `serializeXRayInstrValue()` emits canonical string forms from an `XRayInstrSet`.
- Dependencies/integration: Small utility layer atop `XRayInstrKind`/`XRayInstrMask`; likely used by attribute parsing and AST serialization.
- Risks/study notes: Serialization collapses entry+exit to `function`; unknown strings parse to `None`, so callers must distinguish explicit `none` from invalid input elsewhere if needed.

## `sources/llvm-project/clang/lib/Basic/XRayLists.cpp`
- Purpose: Implements XRay function/file filtering using user-provided special-case list files.
- Important symbols/configuration: `XRayFunctionFilter` owns three `llvm::SpecialCaseList`s: always, never, and unified attribute list; query APIs are `shouldImbueFunction`, `shouldImbueFunctionsInFile`, and `shouldImbueLocation`.
- Dependencies/integration: Uses `SourceManager`, `FileManager`, and VFS-backed `SpecialCaseList::createOrDie`; bridges command-line/configured lists into frontend instrumentation decisions.
- Risks/study notes: Deprecated always/never lists are still checked before/alongside the newer attr list; precedence is “always” before “never”; `createOrDie` implies invalid list files are fatal at construction time.

## `sources/llvm-project/clang/lib/CIR/CMakeLists.txt`
- Purpose: Configures the Clang IR (`CIR`) library subtree build.
- Important symbols/configuration: Adds MLIR include directories from source and build trees; conditionally appends `-Wno-overloaded-virtual` for GCC-but-not-Clang; includes subdirectories `Dialect`, `CodeGen`, `FrontendAction`, `Interfaces`, `Lowering`.
- Dependencies/integration: Ties CIR build to MLIR headers and organizes the CIR component graph within Clang’s CMake build.
- Risks/study notes: The warning suppression is narrowly scoped to GCC compatibility and motivated by MLIR/OpenConversionPattern overload hiding; this file affects compiler flags globally within this subdir.

## `sources/llvm-project/clang/lib/CIR/CodeGen/ABIInfo.h`
- Purpose: Minimal base abstraction for CIR ABI handling.
- Important symbols/configuration: `ABIInfo` stores a reference to `CIRGenTypes`, deletes the default constructor, and has a virtual destructor.
- Dependencies/integration: Serves as a shared base for ABI-specific CIR codegen classes; forward-declares `CIRGenFunctionInfo` and `CIRGenTypes`.
- Risks/study notes: Very small interface in this view; real behavior is elsewhere, so this header mainly establishes ownership/lifetime expectations and polymorphic use.

## `sources/llvm-project/clang/lib/CIR/CodeGen/Address.h`
- Purpose: Defines `clang::CIRGen::Address`, a typed CIR pointer wrapper carrying alignment and a known-nonnull bit.
- Important symbols/configuration: Core state is `PointerIntPair<mlir::Value,1,bool>`, `elementType`, and `CharUnits alignment`; key APIs include `withPointer`, `withAlignment`, `withElementType`, `emitRawPointer`, `getUnderlyingAllocaOp`, and `setKnownNonNull`.
- Dependencies/integration: Sits at the center of CIR codegen memory operations, relying on MLIR `Value`/types, CIR pointer/allocation/cast ops, and Clang `CharUnits`.
- Risks/study notes: Constructor asserts that the pointer’s pointee type matches `elementType`, so type consistency is enforced aggressively; `getUnderlyingAllocaOp()` intentionally peels only alloca-preserving casts; pointer-auth support is explicitly unimplemented via `MissingFeatures`.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAMDGPU.cpp`
- Purpose: Emits AMDGPU/HIP-specific CIR module metadata.
- Important symbols/configuration: `emitAMDGPUMetadata()` sets module attrs for code object version and HIP printf kind; printf kind is `"hostcall"` vs `"buffered"` based on `TargetOptions::AMDGPUPrintfKindVal`.
- Dependencies/integration: Uses `CIRGenModule`, target options, CIR dialect attribute names, and module attribute setting.
- Risks/study notes: Metadata emission is conditional and silent when options are unset; visible scope is module attributes only, not instruction-level lowering.

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenAsm.cpp`
- Purpose: Lowers frontend `AsmStmt` nodes into CIR inline assembly ops, including constraint parsing, operand materialization, clobber handling, result typing, and store-back to outputs.
- Important symbols/configuration: `inferFlavor()` chooses ATT vs Intel; `collectClobbers()` merges explicit and machine clobbers and tracks readonly/readnone properties; `collectInOutConstraintInfos()` asks `TargetInfo` to validate constraints; `emitAsmInputLValue()` / `emitAsmInput()` perform scalarization, immediate folding, or by-reference lowering; `emitAsmStores()` reinterprets/truncates asm results before storing; `CIRGenFunction::emitAsmStmt()` orchestrates the whole lowering into `cir::InlineAsmOp`.
- Dependencies/integration: Deeply tied to `CIRGenFunction`, `CIRGenModule`, `TargetInfo` asm hooks, MLIR/CIR ops and types, semantic diagnostics, and target hooks such as `adjustInlineAsmType()` and `isScalarizableAsmOperand()`.
- Risks/study notes: The file contains many explicit unimplemented paths gated by `MissingFeatures` assertions (`asmVectorType`, `asmGoto`, `asmUnwindClobber`, `asmMemoryEffects`, LLVM assume for flag regs); tied input/output sizing and constraint rewriting are subtle and easy to break; memory-vs-register lowering decisions depend on both target constraint policy and CIR scalarization rules.
