## `sources/llvm-project/clang/lib/Headers/xmmintrin.h`
- Purpose: Clang’s SSE1 intrinsic header for x86/x86_64, defining `__m128`/`__m128_u` vector types, attribute macros, MXCSR control macros, and a large inline wrapper surface over LLVM/Clang x86 builtins.
- Important symbols/configuration: architecture gate (`__i386__`/`__x86_64__` only), hosted-only `mm_malloc.h`, `__DEFAULT_FN_ATTRS{,_SSE2}` target attributes, helper shuffles (`__trunc64`, `__zext128`, `__anyext128`, `__zeroupper64`), alignment macro `_MM_ALIGN16`, shuffle macro `_MM_SHUFFLE`, compare op constants `_CMP_*`, MXCSR masks `_MM_EXCEPT_*`, `_MM_MASK_*`, `_MM_ROUND_*`, `_MM_FLUSH_ZERO_*`.
- Visible API groups: scalar/vector float arithmetic (`_mm_add_*`, `_mm_sub_*`, `_mm_mul_*`, `_mm_div_*`, `_mm_sqrt_*`), approximate reciprocal/rsqrt, compare forms, integer conversions, loads/stores/alignment-sensitive moves, prefetch/streaming stores, shuffle/unpack/move helpers, MMX compatibility helpers, CSR getters/setters, transpose macro.
- Dependencies: `mmintrin.h`, optional `mm_malloc.h`, many `__builtin_ia32_*`, `__builtin_shufflevector`, `__builtin_elementwise_*`; tail-include of `emmintrin.h` when `__SSE2__` for backward compatibility.
- Integration role: this is the public ABI-facing bridge from portable intrinsic names to Clang codegen builtins; its attribute selection and exact type/layout definitions directly affect frontend compatibility with GCC/MSVC intrinsic expectations.
- Risks: heavy reliance on exact alignment and aliasing rules; many interfaces require immediate operands or CPU feature availability; NaN and exception semantics are encoded per intrinsic and easy to misuse; `_mm_maskmove_si64` contains page-boundary trap avoidance logic that is subtle but critical.
- Study notes: separate “pure vector expression” wrappers from true target builtins; note which routines are just utility constructors with no instruction mapping; the file mixes SSE1 names with SSE2-target helpers to emulate legacy MMX/SSE crossovers.

## `sources/llvm-project/clang/lib/Headers/xopintrin.h`
- Purpose: exposes AMD XOP intrinsics through inline wrappers and macros, only when included via `<x86intrin.h>`.
- Important symbols/configuration: inclusion guard enforces indirect inclusion; `__DEFAULT_FN_ATTRS` and `__DEFAULT_FN_ATTRS256` target `"xop"` with min vector width 128/256; constexpr variants enabled for C++11+.
- Visible API groups: multiply-accumulate families (`_mm_macc*`, `_mm_madd*`), horizontal add/subtract families, conditional move (`_mm_cmov_si128`, `_mm256_cmov_si256`), byte permute, rotate/shift/arithmetic shift families, packed compare families via `_mm_com_*` plus `_MM_PCOMCTRL_*`, `vpermil2*` permutes, fractional extract (`_mm_frcz_*`, `_mm256_frcz_*`).
- Dependencies: `fma4intrin.h` and many XOP builtins like `__builtin_ia32_vpmac*`, `vpcom*`, `vpermil2*`, `vfrcz*`; uses vector typedefs from previously included x86 intrinsic headers.
- Integration role: thin frontend compatibility layer mapping Intel-style intrinsic spellings to XOP codegen builtins; keeps older AMD ISA support usable from portable C/C++ source.
- Risks: XOP is niche and effectively legacy; many macros require immediate constants and will fail or pessimize if misused; target attribute means accidental use on unsupported CPUs is a compile/runtime portability hazard.
- Study notes: the compare helper explosion is mostly wrappers over a small set of `_mm_com_{e,}pu*`/`_mm_com_epi*` macros; conditional moves are implemented as pure bitwise selects, not dedicated builtins.

## `sources/llvm-project/clang/lib/Headers/xsavecintrin.h`
- Purpose: exposes XSAVEC state-save intrinsics through `<immintrin.h>`.
- Important symbols/configuration: include-time guard requires `__IMMINTRIN_H`; `__DEFAULT_FN_ATTRS` targets `"xsavec"`; provides `_xsavec` and x86_64-only `_xsavec64`.
- Dependencies: direct wrappers over `__builtin_ia32_xsavec` and `__builtin_ia32_xsavec64`.
- Integration role: frontend declaration surface for processor extended-state save instructions, with docs describing XCR0/mask interaction but no policy logic in code.
- Risks: callers must supply correctly aligned save areas and correct masks; misuse is architectural/ABI-sensitive and not validated here.
- Study notes: this header is intentionally minimal; all semantics are delegated to the builtin and hardware.

## `sources/llvm-project/clang/lib/Headers/xsaveintrin.h`
- Purpose: base XSAVE/XRSTOR intrinsic header, plus XCR accessors.
- Important symbols/configuration: `_XCR_XFEATURE_ENABLED_MASK` compatibility define for MSVC; `__DEFAULT_FN_ATTRS` targets `"xsave"`; wrappers `_xsave`, `_xrstor`, x86_64-only `_xsave64`, `_xrstor64`; `_xgetbv`/`_xsetbv` are macros to builtins except under `_MSC_VER`, where external declarations are emitted.
- Dependencies: `__builtin_ia32_xsave`, `xrstor`, `xgetbv`, `xsetbv`, and 64-bit variants.
- Integration role: central user-facing entry point for xsave-family state save/restore and XCR register access; also adapts behavior for MSVC compatibility mode.
- Risks: MSVC path changes from macro wrappers to external declarations, so name resolution/ABI depends on toolchain mode; no validation of privilege/state support.
- Study notes: this header is the only visible one in the group that exposes both save/restore and feature-control register access.

## `sources/llvm-project/clang/lib/Headers/xsaveoptintrin.h`
- Purpose: exposes optimized XSAVEOPT save intrinsics via `<immintrin.h>`.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS` targets `"xsaveopt"`; wrappers `_xsaveopt` and x86_64-only `_xsaveopt64`.
- Dependencies: `__builtin_ia32_xsaveopt` and `__builtin_ia32_xsaveopt64`.
- Integration role: specialization of the xsave family for optimized save behavior, mirroring the pattern used by the other xsave headers.
- Risks: same ABI/alignment/hardware-support constraints as other xsave headers; nothing in the wrapper enforces them.
- Study notes: structurally identical to `xsavecintrin.h`, differing only in target feature and builtin names.

## `sources/llvm-project/clang/lib/Headers/xsavesintrin.h`
- Purpose: exposes XSAVES/XRSTORS intrinsics for supervisor-aware compacted state save/restore.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS` targets `"xsaves"`; wrappers `_xsaves`, `_xrstors`, and x86_64-only `_xrstors64`, `_xsaves64`.
- Dependencies: direct builtins `__builtin_ia32_xsaves*` / `xrstors*`.
- Integration role: completes the xsave-family header set with the “S” variants while keeping the same wrapper pattern.
- Risks: same architectural sensitivity as the other xsave headers, plus supervisor-state implications that are only documented, not guarded, here.
- Study notes: very small header; useful mainly to trace feature-to-builtin naming conventions across the intrinsic library.

## `sources/llvm-project/clang/lib/Headers/xtestintrin.h`
- Purpose: exposes `_xtest()` for RTM/HLE transaction-state probing.
- Important symbols/configuration: requires `<immintrin.h>`; inline function targets `"rtm"`; comment notes current ambiguity between RTM and HLE.
- Dependencies: `__builtin_ia32_xtest()`.
- Integration role: a single-intrinsic compatibility header for Intel TSX state queries.
- Risks: feature availability is entirely target/hardware dependent; the FIXME explicitly notes incomplete semantic separation of RTM vs HLE.
- Study notes: one-function header, useful as a minimal example of Clang’s intrinsic wrapping style.

## `sources/llvm-project/clang/lib/Headers/yvals_core.h`
- Purpose: compatibility shim around MSVC STL’s `yvals_core.h` when compiling in `_MSC_VER` mode under Clang.
- Important symbols/configuration: if not `_MSC_VER`, it defers to the next system header unchanged; otherwise it includes the real `yvals_core.h` and rewrites `_STL_INTRIN_HEADER` to `<intrin0.h>`.
- Dependencies: `#include_next <yvals_core.h>` and downstream MSVC STL behavior keyed on `_STL_INTRIN_HEADER`.
- Integration role: ensures the MSVC STL pulls Clang’s intrinsic header entrypoint instead of MSVC’s native one.
- Risks: depends on include order and `#include_next` correctness; macro rewriting is intentionally invasive and could break if upstream STL contract changes.
- Study notes: this is a toolchain-integration shim, not a normal library header.

## `sources/llvm-project/clang/lib/Headers/zos_wrappers/builtins.h`
- Purpose: z/OS wrapper that augments the platform’s `builtins.h` with vector intrinsics when appropriate.
- Important symbols/configuration: active only under `__MVS__`; includes the platform’s next `builtins.h`; if `__VEC__` is set, also includes `vecintrin.h`.
- Dependencies: z/OS system headers via `#include_next`, optional vector intrinsic header.
- Integration role: platform-specific compatibility layer to make Clang’s z/OS environment expose expected builtin/vector facilities.
- Risks: inert on non-`__MVS__` builds; behavior depends on system header layout and vector mode macros.
- Study notes: another thin environment shim, similar in spirit to `yvals_core.h` but for z/OS.

## `sources/llvm-project/clang/lib/Index/CMakeLists.txt`
- Purpose: build definition for the `clangIndex` library.
- Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `Core` and `Support`; `add_clang_library(clangIndex ...)` compiles eight sources and exports `IndexingContext.h` as an additional header; links against AST, Basic, Format, Frontend, Lex, Sema, Serialization, ToolingCore, and UnifiedSymbolResolution; depends on generated/option targets `omp_gen` and `ClangDriverOptions`.
- Dependencies: explicit build-time linkage to major frontend/indexing subsystems and formatting/USR generation support.
- Integration role: establishes that comment/XML conversion and indexing passes live in one library with both semantic-analysis and formatting dependencies.
- Risks: `clangFormat` and `clangUnifiedSymbolResolution` are hard link deps because `CommentToXML.cpp` formats declarations and emits USRs; build breakage can cascade from those subsystems.
- Study notes: the file is a quick map of the library’s architectural footprint; it shows indexing is not just AST walking but also presentation/serialization work.

## `sources/llvm-project/clang/lib/Index/CommentToXML.cpp`
- Purpose: converts Clang comment ASTs into HTML and XML representations for indexing/documentation consumers.
- Important symbols/configuration: `FullCommentParts` normalizes a `FullComment` into brief/headerfile/params/tparams/returns/exceptions/misc buckets; two visitors, `CommentASTToHTMLConverter` and `CommentASTToXMLConverter`, render different output schemas; comparators `ParamCommandCommentCompareIndex` and `TParamCommandCommentComparePosition` stabilize param ordering.
- Dependencies: comment AST classes and visitors, `ASTContext`, `Attr` subclasses (`AvailabilityAttr`, `DeprecatedAttr`, `UnavailableAttr`), `SourceManager`, `clang::format` reformatting, USR generation, LLVM string/output utilities.
- Integration role: bridges semantic doc comments to serialized outputs consumed by indexing clients; XML path also enriches output with declaration metadata, source location, USR, availability/deprecation tags, and pretty-printed declarations.
- Notable implementation details: HTML path uses direct tag emission with manual HTML escaping; XML path uses a richer schema, CDATA escaping for raw HTML, declaration pretty-printing via `Decl::print()` then `clang-format`, and emits comment-command semantics (`<Abstract>`, `<Parameters>`, `<Availability>`, etc.).
- Risks: `visitFullComment` in XML unconditionally calls `getSourceTextOfDeclaration(DI, ...)` inside a block even though the `else` branch allows `DI == nullptr`, so correctness depends on `FullComment` having `DeclInfo`; escaping is hand-maintained in two separate functions with slightly different policies; output schema is tightly coupled to AST command traits and attribute classes.
- Study notes: this file is a good entry point for understanding how Clang comment AST categorization differs from final rendered structure, especially the split between freeform discussion blocks and structured param/return metadata.

## `sources/llvm-project/clang/lib/Index/FileIndexRecord.cpp`
- Purpose: implements per-file storage and presentation of indexed declaration/macro occurrences.
- Important symbols/configuration: lazy sorting flag `IsSorted`; `getDeclOccurrencesSortedByOffset()` uses `llvm::stable_sort`; `addDeclOccurence` and `addMacroOccurence` append `DeclOccurrence` records; `removeHeaderGuardMacros()` filters macros whose `MacroInfo` marks them as header guards; `print()` dumps filename/line/column plus decl or macro name.
- Dependencies: `FileIndexRecord.h`, `DeclTemplate.h`, `SourceManager`, `llvm::sys::path`.
- Integration role: backing container for indexing output keyed by file, with ordering normalized only on demand.
- Risks: mutable lazy-sort state means const reads mutate internal ordering; spelling uses `Occurence` typo consistently in API; print path assumes source locations can be resolved to presumed locations.
- Study notes: the use of canonical decl assertions in `addDeclOccurence` shows file records are intended to aggregate references against deduplicated symbol identities.

## `sources/llvm-project/clang/lib/Index/FileIndexRecord.h`
- Purpose: declares `FileIndexRecord`, the per-file occurrence store used by the indexing subsystem.
- Important symbols/configuration: fields `FID`, `IsSystem`, mutable `IsSorted`, mutable `std::vector<DeclOccurrence> Decls`; public APIs for sorted retrieval, adding decl/macro occurrences, stripping header-guard macros, and debug printing.
- Dependencies: `SourceLocation`, `DeclOccurrence`, `IndexSymbol`, LLVM `ArrayRef`/`SmallVector`, `MacroInfo`/`Decl` types via included headers.
- Integration role: compact state object passed around indexing flows to accumulate and later emit file-local symbol data.
- Risks: public API exposes order-sensitive behavior but only guarantees sorted order through one accessor; mutation through `mutable` can surprise consumers in concurrent contexts.
- Study notes: read alongside the `.cpp` to see the intended lifecycle: append unsorted during indexing, sort lazily for serialization/output, optionally scrub preprocessing noise.

## `sources/llvm-project/clang/lib/Index/IndexBody.cpp`
- Purpose: indexes symbol references and roles inside statement/expression bodies using a `RecursiveASTVisitor`.
- Important symbols/configuration: `BodyIndexer` tracks `StmtStack` to infer parent context; `getRolesForRef()` derives `Read`, `Write`, `AddressOf`, `Call`, `Dynamic`, and relation roles from surrounding AST patterns; `addCallRole()` attaches `RelationCalledBy`; special handling exists for dependent references via `HeuristicResolver`, Objective-C messaging/property forms, constructors/destructors/operators, designated initializers, lambda captures, init-list semantic vs syntactic forms, concepts, and type constraints.
- Dependencies: `IndexingContext`, AST nodes for C++/ObjC/concepts/lambdas, `RecursiveASTVisitor`, `clang::Sema::HeuristicResolver`.
- Integration role: this is the statement-level half of indexing, complementing declaration indexing by classifying how symbols are used inside executable or dependent code.
- Risks: role inference is heuristic and parent-stack based, so subtle AST form changes can alter roles; dependent reference indexing intentionally bails if overload resolution yields anything other than one target; `TraverseInitListExpr` must manually avoid duplicate visits due to semantic/syntactic duality.
- Study notes: the file’s value is in its special cases, not the traversal boilerplate. Focus on `getRolesForRef`, ObjC dynamic dispatch handling, and the semantic/syntactic init-list split to understand Clang’s indexing fidelity.

## `sources/llvm-project/clang/lib/Index/IndexDecl.cpp`
- Purpose: indexes declarations, declaration contexts, template structures, and declaration-associated bodies/types using a `ConstDeclVisitor`.
- Important symbols/configuration: macros `TRY_DECL`/`TRY_TO` short-circuit on filtering or consumer failure; `IndexingDeclVisitor` centralizes handling for functions, vars, fields, ObjC entities, namespaces, using declarations, templates, concepts, friends, imports, and static asserts; `handleDeclarator()` indexes type source, qualifiers, params, default args, and trailing requires clauses; `gatherTemplatePseudoOverrides()` approximates specialization-to-pattern relations in class template specializations.
- Dependencies: `IndexingContext`, core AST decl/attr/template classes, `IndexDataConsumer`, `IndexSymbol`.
- Integration role: main declaration-side dispatcher for the indexing library, feeding `IndexingContext` with symbol declarations, references, relationships (`OverrideOf`, `SpecializationOf`, `AccessorOf`, `ExtendedBy`, `BaseOf`), and nested traversal into bodies/types/template args.
- Notable implementation details: Objective-C handling is extensive, including implicit accessors, synthesized ivars, category/interface/protocol relationships, and property-accessor relations; template parameter indexing honors defaults and concept constraints; free-standing tag definitions are handled differently from forward decls.
- Risks: behavior is highly policy-driven by `IndexingContext` flags (`shouldIndex`, parameter/template/local-symbol policies, implicit instantiations); pseudo-override matching for template specializations is approximate and name/arity based; some paths intentionally suppress duplicates by deferring to container-level handling.
- Study notes: this is the highest-value file for understanding index graph construction. Follow `VisitFunctionDecl`, `VisitObjCPropertyImplDecl`, `VisitTemplateDecl`, and `indexTopLevelDecl` to see how symbol identity, relationships, and recursive traversal are layered.
