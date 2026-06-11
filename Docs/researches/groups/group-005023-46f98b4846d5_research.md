## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute-simd.c`
- Purpose: AST regression for `#pragma omp target teams distribute simd`, covering single-loop, nested-loop, and `collapse(1|2)` forms via `test_one` through `test_five`.
- Important symbols/configuration: `%clang_cc1 -triple x86_64-unknown-unknown -fopenmp -ast-dump` is checked with `FileCheck --match-full-lines -implicit-check-not=openmp_structured_block`; key nodes are `OMPTargetTeamsDistributeSimdDirective`, `OMPCollapseClause`, implicit `OMPFirstprivateClause`, repeated `CapturedStmt`/`CapturedDecl`, `CapturedRecordAttr`, `OMPCaptureKindAttr`, `AlwaysInlineAttr`, and implicit params such as `.global_tid`, `.bound_tid`, `.part_id`, `.privates`, `.copy_fn`, `.task_t`, `dyn_ptr`, and `__context`.
- Dependencies/integration role: depends on Clang AST dump spelling and OpenMP capture/outlining behavior for the combined target+teams+distribute+simd directive; it verifies that enclosing loop-bound parameters are captured into the outlined regions.
- Risks/study notes: very brittle to AST formatting, implicit parameter naming, or capture-layer refactors; the reused loop variable name `i` intentionally stresses nested-scope handling, and `test_five` is useful for seeing `collapse(2)` on a 3-loop nest without flattening the third loop out of the dump.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute.c`
- Purpose: AST regression for `#pragma omp target teams distribute`, using the same five loop-shape scenarios as the simd variant.
- Important symbols/configuration: same `%clang_cc1` + `FileCheck` harness; primary node is `OMPTargetTeamsDistributeDirective` with optional `OMPCollapseClause`, implicit `OMPFirstprivateClause`, multiple `CapturedStmt` layers, `CapturedRecordAttr`, `OMPCaptureKindAttr`, `AlwaysInlineAttr`, and team/task-style implicit params.
- Dependencies/integration role: exercises the non-SIMD path for combined target/teams/distribute outlining and confirms how loop bounds and enclosing state enter the capture records.
- Risks/study notes: highly coupled to current dump layout; compared with the simd file, this test shows a different capture shape in some `DeclRefExpr`/`FieldDecl` locations, which is a useful clue that `distribute` and `distribute simd` do not share identical AST capture plumbing.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams.c`
- Purpose: minimal AST check for `#pragma omp target teams` with an empty structured body.
- Important symbols/configuration: the harness is the same `-fopenmp -ast-dump` + full-line `FileCheck`; the key node is `OMPTargetTeamsDirective`, and the dump expects three capture layers with `CapturedStmt`, `CapturedDecl`, `CapturedRecordAttr`, `AlwaysInlineAttr`, and implicit params including `.global_tid`, `.bound_tid`, `.part_id`, `.privates`, `.copy_fn`, `.task_t`, `dyn_ptr`, and `__context`.
- Dependencies/integration role: acts as a baseline for how Clang models a target-teams region even when the body is only a `NullStmt`, exposing the extra outlined regions introduced by `teams`.
- Risks/study notes: fragile to any change in outlining depth or implicit ABI names; comparing this file with plain `target` is the quickest way to isolate what `teams` adds to the AST.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-update.c`
- Purpose: AST regression for the standalone data-motion directive `#pragma omp target update to(x)`.
- Important symbols/configuration: the run line again uses `%clang_cc1 ... -fopenmp -ast-dump`; the dump checks `OMPTargetUpdateDirective` marked `openmp_standalone_directive`, an `OMPToClause` referencing `x`, and a synthetic `CapturedStmt` containing an empty `CompoundStmt` plus task-style implicit params and `AlwaysInlineAttr`.
- Dependencies/integration role: verifies that a standalone target-update directive still gets modeled with an outlined runtime wrapper even though it has no structured statement body.
- Risks/study notes: brittle to how Clang chooses to represent standalone directives; notable detail is that the only explicit source operand is the `to(x)` reference, with no implicit `firstprivate` clause.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target.c`
- Purpose: minimal AST check for `#pragma omp target` with a `NullStmt` body.
- Important symbols/configuration: checked under `%clang_cc1 -fopenmp -ast-dump`; the expected node is `OMPTargetDirective`, with an inner capture carrying `__context` and `dyn_ptr`, and an outer outlined task-like capture carrying `.global_tid`, `.part_id`, `.privates`, `.copy_fn`, `.task_t`, `__context`, plus `AlwaysInlineAttr` and `CapturedRecordAttr`.
- Dependencies/integration role: provides the baseline offload-region AST shape before adding `teams`, `distribute`, or data clauses.
- Risks/study notes: sensitive to capture-layer count and implicit param ordering; reading this beside `target teams` makes the extra teams-specific outlining obvious.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-task.c`
- Purpose: regression for `#pragma omp task detach(evt)` and the event-handle capture semantics it triggers.
- Important symbols/configuration: defines `omp_event_handle_t` as `unsigned long`; the AST must contain `OMPTaskDirective`, `OMPDetachClause`, an implicit `OMPFirstprivateClause` for `evt`, a `CapturedStmt`, `AlwaysInlineAttr`, and the standard task outlined-function params ending in `__context`.
- Dependencies/integration role: checks that detached-task semantics preserve both the detach operand and the implicit firstprivate capture in the AST, including the spelled typedef type in `DeclRefExpr`.
- Risks/study notes: brittle to detach lowering changes; this is a good file for studying how OpenMP task clauses can induce implicit data-sharing clauses beyond what appears in source.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskgroup.c`
- Purpose: minimal AST regression for the structured synchronization directive `#pragma omp taskgroup`.
- Important symbols/configuration: same AST-dump/FileCheck harness; the expected node is `OMPTaskgroupDirective` with a single `CapturedStmt` and a `CapturedDecl` containing only a `NullStmt` and implicit `__context`.
- Dependencies/integration role: serves as the lightweight baseline for region-style task synchronization that is not lowered like a full task body.
- Risks/study notes: especially sensitive to whether Clang models `taskgroup` as a captured structured region or as a standalone directive; unlike `task` and `taskloop`, there is no `AlwaysInlineAttr` or task runtime parameter pack in the checked dump.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskloop-simd.c`
- Purpose: AST regression for `#pragma omp taskloop simd`, again covering 1-loop, 2-loop, and `collapse(1|2)` cases.
- Important symbols/configuration: key node is `OMPTaskLoopSimdDirective`; checks include `OMPCollapseClause`, implicit `OMPFirstprivateClause`, a single `CapturedDecl` holding the loop nest, and taskloop-specific implicit params `.lb`, `.ub`, `.st`, `.liter`, `.reductions` in addition to the normal task params and `__context`.
- Dependencies/integration role: validates the taskloop scheduling ABI surface visible in the AST while distinguishing the SIMD-flavored directive node from plain taskloop.
- Risks/study notes: brittle to loop canonicalization and taskloop ABI naming; the repeated `i` shadowing and the capture of `x`, `y`, and `z` make this a good study file for how taskloop-simd packages loop-control state.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskloop.c`
- Purpose: AST regression for plain `#pragma omp taskloop`, using the same five loop/collapse scenarios as the simd variant.
- Important symbols/configuration: the checked root is `OMPTaskLoopDirective`; expected supporting nodes include `OMPCollapseClause`, implicit `OMPFirstprivateClause`, one `CapturedDecl` for the loop nest, `AlwaysInlineAttr`, and the same taskloop implicit params `.lb`, `.ub`, `.st`, `.liter`, `.reductions`, `__context`, plus standard task wrapper parameters.
- Dependencies/integration role: baseline test for taskloop AST construction and loop-scheduling metadata without SIMD decoration.
- Risks/study notes: fragile to dump-format churn and taskloop outlining changes; comparing this file to `taskloop-simd` isolates the directive-node difference while keeping the rest of the ABI/capture structure nearly identical.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskwait.c`
- Purpose: minimal AST regression for standalone `#pragma omp taskwait`.
- Important symbols/configuration: same `%clang_cc1 -fopenmp -ast-dump` harness; the only checked OpenMP node is `OMPTaskwaitDirective`, marked `openmp_standalone_directive`.
- Dependencies/integration role: acts as the synchronization-only baseline showing that taskwait is represented without a captured region or outlined helper.
- Risks/study notes: extremely brittle to any future decision to add synthetic wrapper nodes; its simplicity makes it useful as a sentinel for standalone-directive AST behavior.

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskyield.c`
- Purpose: minimal AST regression for standalone `#pragma omp taskyield`.
- Important symbols/configuration: uses the same AST-dump/FileCheck setup; the only expected node is `OMPTaskyieldDirective`, also marked `openmp_standalone_directive`.
- Dependencies/integration role: complements `taskwait` by checking another synchronization/control directive that should remain bodyless in the AST.
- Risks/study notes: just as brittle as `taskwait` to representational changes; the file is mainly valuable as a compact canary for directive spelling and standalone-node classification.
