## `sources/llvm-project/llvm/lib/Transforms/IPO/MemProfContextDisambiguation.cpp`

This chunk covers the late ThinLTO/module application path for MemProf context disambiguation, indirect-call promotion support, pass entry points, and cleanup of MemProf metadata/attributes.

**Purpose:** apply cloning decisions from a `ModuleSummaryIndex` to IR, assign `memprof` allocation attributes to cloned callsites, promote indirect calls when cloned contexts require different callees, and strip temporary profiling metadata after use. It also exposes the new pass-manager `run` methods for module and summary-index modes.

**Important symbols/configuration:**
- `MemProfContextDisambiguation::applyImport` visible tail: walks functions/calls, matches summaries, creates clones, updates allocation call attributes, handles direct calls, indirect calls, and synthesized tail-call callsites.
- `recordICPInfo`: records indirect-call promotion work when profile candidates map to cloned callee versions.
- `performICP`: performs `pgo::promoteIndirectCall`, rewrites promoted direct calls to target original or `getMemProfFuncName(..., CloneNo)` clones, and updates `MD_prof`.
- `CallsiteContextGraph::process`: main graph workflow: optional dump/dot export, verify, `identifyClones`, `assignFunctions`, optional size reporting.
- `processModule`: chooses import-application mode when `ImportSummary` exists, otherwise builds `ModuleCallsiteContextGraph` if `SupportsHotColdNew`.
- Constructor validates dot export options and optionally loads `MemProfImportSummary` for testing.
- `MemProfRemoveInfo::run`: removes `memprof` function attributes and `MD_memprof` / `MD_callsite`.
- Relevant flags/options referenced: `SupportsHotColdNew`, `DumpCCG`, `ExportToDot`, `VerifyCCG`, `MemProfReportHintedSizes`, `DotGraphScope`, `AllocIdForDot`, `ContextIdForDot`, `MemProfImportSummary`, `MaxSummaryIndirectEdges`, `MemProfRequireDefinitionForPromotion`, `MemProfICPNoInlineThreshold`.

**Dependencies:** this code is tightly coupled to LLVM IR (`Module`, `Function`, `CallBase`, metadata, attributes), ThinLTO summaries (`ModuleSummaryIndex`, `FunctionSummary`, `CallsiteInfo`, `ValueInfo`, `AliasSummary`), optimization remarks (`OptimizationRemarkEmitter`, `ORE`), PGO indirect-call promotion utilities (`pgo::promoteIndirectCall`, `annotateValueSite`), and cloning state via `ValueToValueMapTy`.

**Integration role:** in ThinLTO backend mode, summaries drive concrete IR mutations: allocation calls get hot/cold `memprof` attributes, direct calls are redirected to cloned functions, indirect calls are promoted and then redirected to cloned callees where needed. In non-import mode, this constructs and processes a callsite-context graph to decide cloning. Afterward, metadata cleanup prevents stale `MD_memprof` / `MD_callsite` from affecting later passes.

**Risks / invariants:**
- Several paths assume IR instruction order matches summary order, guarded by debug-only stack-id checks.
- Imported/local/alias summary cases are skipped or special-cased; incorrect summary lookup would silently avoid cloning in release builds.
- `VMaps[J - 1]->empty()` represents duplicate clone handling through alias/declaration; users must preserve this convention when changing clone creation.
- ICP mutates calls after traversal to avoid invalidating iteration; moving promotion earlier could break traversal.
- `MemProfRemoveInfo` asserts that `MD_memprof` does not exist without `MD_callsite`; malformed IR/profile metadata may trip debug builds.
- Promotion can be skipped when targets are unavailable, illegal to promote, or definitions are required but missing.

**Study notes:** read this chunk as the bridge between profile-summary decisions and actual IR. The central pattern is: match call/allocation metadata to summary nodes, ensure enough function clones exist, then specialize each clone’s allocation attributes and callees. The cleanup pass is equally important because MemProf metadata is temporary control data, not intended to survive once decisions have been applied or disabled.
