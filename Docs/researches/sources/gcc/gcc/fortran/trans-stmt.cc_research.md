# Research: sources/gcc/gcc/fortran/trans-stmt.cc

## Purpose

`trans-stmt.cc` is the main gfortran executable-statement lowering implementation. It converts frontend statement IR (`gfc_code`) into GCC GENERIC `tree` form for a wide span of Fortran constructs: labels and gotos, calls and returns, IF/arithmetic IF, DO/DO WHILE/DO CONCURRENT/FORALL, SELECT variants, WHERE, CRITICAL and coarray synchronization, BLOCK constructs, and ALLOCATE/DEALLOCATE.

The file does not merely emit direct tree nodes. It also resolves statement-level dependencies, builds scalarizing loop nests for array semantics, injects runtime checks, selects runtime-library entry points, and stitches together pre/post evaluation blocks using gfortran’s `gfc_se`, `stmtblock_t`, and scalarization helpers.

## Important APIs/Data Structures

### Public entry points implemented here

- `gfc_trans_label_here`, `gfc_trans_label_assign`, `gfc_trans_goto`, `gfc_trans_entry`
- `gfc_trans_call`, `gfc_trans_return`, `gfc_trans_pause`, `gfc_trans_stop`
- `gfc_trans_fail_image`, `gfc_trans_sync_stat`
- `gfc_trans_form_team`, `gfc_trans_change_team`, `gfc_trans_end_team`, `gfc_trans_sync_team`
- `gfc_trans_lock_unlock`, `gfc_trans_event_post_wait`, `gfc_trans_sync`
- `gfc_trans_if`, `gfc_trans_arithmetic_if`, `gfc_trans_critical`
- `gfc_trans_block_construct`
- `gfc_trans_do`, `gfc_trans_do_while`, `gfc_trans_do_concurrent`, `gfc_trans_forall`
- `gfc_trans_select`, `gfc_trans_select_type`, `gfc_trans_select_rank`
- `gfc_trans_where`
- `gfc_trans_cycle`, `gfc_trans_exit`
- `gfc_trans_allocate`, `gfc_trans_deallocate`

### Key local helper structures

- `iter_info`
  Stores one FORALL/DO CONCURRENT iterator’s lowered loop state: loop variable, bounds, step, loop annotations, and link to the next iterator.
- `forall_info`
  Tracks a FORALL or DO CONCURRENT nest, including iterator chain, mask temporary/index, nest depth metadata, total size, parent nest, and `do_concurrent` mode.

### Important local helpers

- `replace_ss`
  Rewrites a scalarization descriptor (`gfc_ss`) in both `gfc_se` and loop metadata when elemental dependency handling swaps a live array section for a temporary.
- `gfc_conv_elemental_dependencies`
  Detects conflicting INTENT(IN/OUT/INOUT) array argument dependencies for elemental subroutine calls and creates temporaries plus copy-back/unpack code.
- `get_intrinsic_for_code`
  Recovers the intrinsic symbol associated with a CALL-like node.
- `gfc_trans_call_acc_attach_detach`
  Specialized path for OpenACC attach/detach routines where descriptor temporaries would otherwise break the intended pointer attachment semantics.
- `gfc_trans_simple_do`
  Fast path for integer DO loops with step `+1` or `-1`.
- `gfc_evaluate_where_mask`, `gfc_trans_where_assign`, `gfc_trans_where_2`, `gfc_trans_where_3`
  WHERE mask materialization and assignment lowering, including a conservative single-pass optimization for simple dependence-free WHERE forms.
- `check_forall_dependencies`, `forall_make_variable_temp`, `cleanup_forall_symtrees`
  FORALL dependency handling when lhs references its own data or overlapping substrings/components.
- `allocate_get_initializer`
  Determines whether ALLOCATE needs a default initializer for derived/class objects.

### Core shared data structures from dependencies

- `gfc_code`
  Frontend executable statement node and block linkage.
- `gfc_se`
  Statement/expression lowering state with `pre`, `post`, `finalblock`, current `expr`, `string_length`, and loop/scalarization context.
- `stmtblock_t` and `gfc_wrapped_block`
  Block builders used to sequence emitted GENERIC trees.
- `gfc_ss`, `gfc_loopinfo`
  Scalarization and array-section analysis state.
- `tree`
  GCC GENERIC node type used for all emitted IR.

## Control Flow

### Statement lowering style

Most routines follow the same skeleton:

1. Initialize a lowering context (`gfc_se` or raw `stmtblock_t`).
2. Convert input expressions into trees, collecting side effects in `pre` blocks.
3. Build statement GENERIC trees or runtime calls.
4. Append cleanup/post-evaluation blocks.
5. Return a finished block tree.

This pattern is visible in label assignment, CALL/RETURN, STOP/PAUSE, synchronization statements, control-flow constructs, and allocation logic.

### Labels, gotos, and returns

- `gfc_trans_label_here` and `gfc_trans_entry` emit `LABEL_EXPR`.
- `gfc_trans_label_assign` stores either a target-label address or a format string payload into the auxiliary storage associated with an ASSIGN target variable.
- `gfc_trans_goto` has two paths:
  direct label goto emits a direct `GOTO_EXPR`;
  assigned goto lowers the label variable, runtime-checks that it is a target label (`len == -1` convention), then jumps through the stored address.
- `gfc_trans_return` supports alternate return values by writing through the fake result declaration and then emitting the generic return.

### CALL lowering

`gfc_trans_call` is one of the central routines:

1. Detect the OpenACC attach/detach special case and delegate if needed.
2. Build a fresh statement block because actual arguments may require pre-evaluation.
3. If the subroutine is elemental and has array-valued actual arguments, walk arguments into an `ss` chain and scalarize the call.
4. For non-scalar elemental cases, run `gfc_conv_elemental_dependencies` before loop generation so output arrays can be protected with temporaries and copy-back code.
5. For plain calls, dispatch through `gfc_conv_procedure_call`; for intrinsic `MVBITS`, use the dedicated inlining path.
6. If the call uses alternate return, assign the computed selector into the follow-on SELECT target symbol.

The scalarized path constructs loop metadata, optional mask handling, loop body invocation, and post blocks before cleaning up loop state.

### IF and arithmetic IF

- `gfc_trans_if_1` recursively lowers IF/ELSEIF/ELSE chains into nested `COND_EXPR` trees so incomplete statement folding does not corrupt the tree shape.
- `gfc_trans_if` creates an exit label first, translates the body chain, then appends the label so nested EXIT statements can target it.
- `gfc_trans_arithmetic_if` pre-evaluates the numeric condition and emits a compact branch tree, with optimized cases when labels coincide.

### DO, DO WHILE, CYCLE, EXIT

DO lowering is split between a fast path and the general standard-conforming path:

- `gfc_trans_simple_do`
  Used for integer loops with unit step. It initializes the induction variable, inserts runtime checks for infinite iteration or loop-variable modification when enabled, emits a bare `LOOP_EXPR`, and uses `cycle_label`/`exit_label` gotos for CYCLE/EXIT integration.
- `gfc_trans_do`
  Evaluates `from`, `to`, and `step` once; runtime-checks zero step; uses unsigned loop-count-minus-one arithmetic for integer loops to avoid signed overflow; and emits the body followed by increment/decrement/exit logic.
- `gfc_trans_do_while`
  Emits a `LOOP_EXPR` whose first action is evaluating the condition and jumping to an exit label when false.
- `gfc_trans_cycle` and `gfc_trans_exit`
  Resolve the pre-created labels stored on the owning construct node and emit gotos.

### SELECT lowering

- `gfc_trans_select`
  Dispatches by expression type to logical, integer/unsigned, or character case translation.
- `gfc_trans_select_type`
  Uses vtable identity instead of ordinary switch logic because type descriptors are not naturally ordered; it therefore builds an if-chain.
- `gfc_trans_select_rank`
  Reads descriptor rank, including the assumed-rank `rank(*)` special case represented internally via `-1`, then emits case-by-case conditionals.

All SELECT variants establish an exit label so translated case bodies can jump to the end of the construct.

### FORALL, DO CONCURRENT, and WHERE

These are the most scalarization-heavy areas in the file.

- `gfc_trans_forall_1`
  Builds iterator temporaries and mask storage, optionally emits a pre-pass that materializes the mask array, and then lowers each nested executable item. Assignments, pointer assignments, nested FORALL, nested WHERE, and interface-generated assignment calls each get special handling.
- `gfc_trans_forall`
  Thin wrapper over `gfc_trans_forall_1`.
- `gfc_trans_do_concurrent`
  Reuses the FORALL machinery and marks `do_concurrent` mode, including locality handling and a dedicated cycle label.
- `gfc_evaluate_where_mask`
  Scalarizes the WHERE condition into temporary mask arrays and combines it with inherited masks from outer WHERE/FORALL nests.
- `gfc_trans_where`
  Chooses between:
  a fast fused path (`gfc_trans_where_3`) for simple dependence-free WHERE/ELSEWHERE assignments;
  or the general recursive mask-driven lowering via `gfc_trans_where_2`.

Dependency analysis is conservative on purpose. The code prefers temporaries when overlap or self-reference could violate Fortran semantics.

### BLOCK, CRITICAL, and coarray synchronization

- `gfc_trans_block_construct`
  Processes block-local symbols, creates an exit label, lowers the namespace body with `gfc_trans_code`, wraps OpenACC structured blocks if needed, and finalizes deferred vars/associates.
- `gfc_trans_critical`
  Lowers CRITICAL regions, integrating synchronization/status handling where required.
- `gfc_trans_sync_stat`
  Normalizes optional `STAT=` and `ERRMSG=` arguments for sync-family runtime calls, including type-fixing via temporaries when `STAT` is not backend `integer_type_node`.
- `gfc_trans_form_team`, `gfc_trans_change_team`, `gfc_trans_end_team`, `gfc_trans_sync_team`, `gfc_trans_lock_unlock`, `gfc_trans_event_post_wait`, `gfc_trans_sync`, `gfc_trans_fail_image`
  Mostly map Fortran coarray statements to `libgfortran` CAF runtime entry points when `flag_coarray == GFC_FCOARRAY_LIB`, otherwise some fall back to `trans_exit()`.

### ALLOCATE and DEALLOCATE

`gfc_trans_allocate` is one of the largest routines in the file because it has to reconcile many language cases:

1. Prepare `STAT=` and optional `ERRMSG=` handling and labels.
2. Pre-evaluate `SOURCE=`/`MOLD=` (`expr3`) once, deciding whether it is used as source object, mold, or array descriptor.
3. For class and derived types, extract or synthesize `_vptr`, `_len`, and element-size information.
4. Handle scalar vs array allocation, coarray cases, OpenMP allocator metadata, default initializers, PDT/class behavior, and runtime error reporting.
5. Emit cleanup/finalization blocks for temporaries or allocatable components when needed.

`gfc_trans_deallocate` mirrors this complexity in teardown form:

1. Prepare optional `STAT=`/`ERRMSG=` bookkeeping.
2. For each object, convert it to descriptor/pointer form.
3. Deallocate PDT components and allocatable subcomponents when required.
4. Use descriptor-aware or scalar deallocation helpers.
5. Reset class vptr/len fields after deallocation.
6. Populate error strings and write final `STAT=`.

## Dependencies

The include list shows this file sits at the center of several gfortran lowering subsystems:

- GCC core and tree-building headers
  `tree.h`, `fold-const.h`, `stringpool.h`, `coretypes.h`
- Frontend state and common lowering helpers
  `gfortran.h`, `trans.h`, `trans-types.h`, `trans-array.h`, `trans-const.h`
- Its own declaration header
  `trans-stmt.h`
- Dependency analysis
  `dependency.h`

Operationally it depends on a large set of helper APIs supplied by neighboring modules:

- expression conversion: `gfc_conv_expr*`, `gfc_trans_assignment`, `gfc_trans_pointer_assignment`
- array scalarization: `gfc_walk_expr`, `gfc_add_ss_to_loop`, `gfc_conv_loop_setup`, `gfc_trans_scalarizing_loops`
- runtime helpers: `gfor_fndecl_*`, `gfc_deallocate_*`, `gfc_trans_runtime_check`
- symbol/descriptor helpers: `gfc_get_symbol_decl`, `gfc_conv_descriptor_*`, class vptr/len utilities

## Integration Points

- Frontend executable IR to backend GENERIC
  This file is the bridge from `gfc_code` statement trees to GCC `tree` statements for most non-I/O executable constructs.
- Neighbor translation units
  It delegates expression-level work to `trans-expr.cc`, array/scalarization details to `trans-array` helpers, directive lowering to OpenMP/OpenACC code, and some runtime/data-type support to other frontend utilities.
- Runtime library
  STOP/PAUSE, coarray sync/team operations, fail-image, allocation, and deallocation logic all bind to specific `libgfortran` helper declarations.
- Diagnostic/runtime-check framework
  DO loop checks, assigned GOTO validation, sync status adaptation, and allocation/deallocation failure reporting integrate with gfortran runtime-check and warning pathways.

## Risks

- Very high complexity concentration
  `trans-stmt.cc` is more than 8,000 lines and mixes many statement families, so local edits can have wide semantic blast radius.
- Semantic dependence on helper conventions
  Many paths rely on subtle invariants such as descriptor shape rules, `STAT=` integer backend type normalization, label storage conventions for ASSIGNed GOTO, and pre/post block ordering.
- Conservative but fragile dependency handling
  FORALL/WHERE/elemental call overlap detection prefers temporaries, but missing a corner case can silently change program meaning.
- Runtime fallback asymmetry
  Some coarray statements call `trans_exit()` when CAF runtime support is unavailable, which is easy to miss as an integration behavior.
- Control-flow label coupling
  `cycle_label` and `exit_label` are stored on construct nodes and must be created before nested body translation. Reordering can break CYCLE/EXIT semantics.
- Allocation path maintenance risk
  ALLOCATE/DEALLOCATE contain many type- and attribute-specific branches for CLASS, PDT, coarray, SOURCE/MOLD, and error handling. Regressions here are likely to be subtle and input-dependent.

## Test/Build Signals

- Build signal
  This file is compile-critical for the gfortran frontend. Signature or include drift should fail compilation quickly.
- Targeted behavioral signals
  Useful regression coverage would come from Fortran tests exercising:
  label assignment and assigned GOTO,
  alternate return,
  elemental subroutine calls with overlapping array actuals,
  DO loops with runtime checking enabled,
  SELECT TYPE and SELECT RANK,
  WHERE/FORALL/DO CONCURRENT dependence cases,
  CRITICAL/coarray sync/team/lock/event statements,
  ALLOCATE/DEALLOCATE with CLASS, PDT, SOURCE=, MOLD=, STAT=, and ERRMSG=.
- Runtime signal
  Several paths intentionally emit runtime checks or runtime-library calls, so failures may surface only in executed tests rather than compile-only tests.
