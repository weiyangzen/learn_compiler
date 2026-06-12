# Research: sources/gcc/gcc/m2/gm2-gcc/m2statement.cc

## Purpose
`m2statement.cc` is the GNU Modula-2 statement-construction layer over GCC trees. It builds assignments, calls, returns, labels, conditionals, inline asm, module init functions, and try/finally constructs, and it finalizes frontend functions into GCC’s compilation pipeline.

## Important APIs/data structures
- Global state:
  - `param_list`: accumulated actual parameters for the next call
  - `last_function`: retained value-producing call tree until consumed
- Function lifecycle:
  - `m2statement_BuildStartFunctionCode`
  - `m2statement_BuildEndFunctionCode`
  - `m2statement_BuildPushFunctionContext`
  - `m2statement_BuildPopFunctionContext`
  - `m2statement_SetBeginLocation`
  - `m2statement_SetEndLocation`
- Statement/value builders:
  - assignments: `BuildAssignmentTree`, `BuildAssignmentStatement`, `CopyByField`, `CopyMemcpy`
  - calls: `BuildParam`, `BuildProcedureCallTree`, `BuildIndirectProcedureCallTree`, `BuildFunctionCallTree`, `BuildFunctValue`, `BuildCall2`, `BuildCall3`, `BuildBuiltinCallTree`
  - control flow: `BuildGoto`, `DeclareLabel`, `BuildIfThenDoEnd`, `BuildIfThenElseEnd`, `IfExprJump`, `IfBitInSetJump`
  - module init functions: `BuildStart`, `BuildEnd`, `BuildCallInner`
  - cleanup/exception support: `BuildTryFinally`, `BuildCleanUp`
  - inline asm: `BuildAsm`
- Internal helpers implement structured copy semantics:
  - `copy_record_fields`
  - `copy_array`
  - `copy_strncpy`
  - `CopyByField_Lower`

## Control flow
- `BuildStartFunctionCode` announces the function, installs it as `current_function_decl`, pushes function scope, allocates GCC function state, resets `DECL_SAVED_TREE`, and marks parameters and linkage attributes.
- `BuildEndFunctionCode` attaches the finished block to the function, finishes block code, dumps pre-genericized gimple, runs `gm2_genericize`, optionally finalizes the cgraph node, dumps post-genericized gimple for non-nested functions, and tears down `cfun`.
- Call construction is stateful:
  - `BuildParam` prepends/extends `param_list`
  - `BuildProcedureCallTree` / `BuildIndirectProcedureCallTree` linearize `param_list` into an arg array and either return a void call tree or store a valued call in `last_function`
  - `BuildFunctValue` converts `last_function` into an assignment tree and clears it
- Assignment logic branches on shape:
  - direct `MODIFY_EXPR` for compatible trees
  - address conversion for function assignments
  - bulk `memcpy` for array constructors
  - recursive field/element copies or `strncpy` when GCC strict type equivalence is not available
- `IfExprJump` builds a nested statement list containing a goto and wraps it in a `COND_EXPR`.
- `BuildStart`/`BuildEnd` model module initialization as a synthetic function returning `INTEGER`.

## Dependencies
- Heavy dependencies on GCC frontend internals through `gcc-consolidation.h`, `gm2-lang.h`, and `m2-tree.h`.
- Uses gm2 helpers from `m2assert`, `m2block`, `m2decl`, `m2expr`, `m2tree`, `m2treelib`, `m2type`, `m2convert`, `m2builtins`, and `m2pp`.
- Calls GCC/backend services such as `announce_function`, `allocate_struct_function`, `gm2_genericize`, `cgraph_node::finalize_function`, `push_function_context`, and `pop_function_context`.

## Integration points
- Sits at the center of frontend lowering: parser/semantic layers can translate Modula-2 statements into GCC trees through this file.
- Uses `m2pp_dump_gimple` for diagnostic dumps around genericization.
- Uses `m2treelib` and `m2type` to coordinate low-level tree building and type-compatibility decisions.
- Depends on `m2block` for scope, statement-list, and label management.

## Risks
- `param_list` and `last_function` are global mutable state; nested or misordered call-building sequences can corrupt semantics.
- Copy semantics rely on `m2type_IsGccStrictTypeEquivalent`, which intentionally rejects some cases and forces bulk-copy fallbacks; subtle mismatches can affect correctness or debugging info.
- Function finalization paths differ for nested vs non-nested functions, so bugs may be mode-specific.
- Several builders mutate GCC usage/side-effect flags manually; omissions can cause optimizer or RTL issues.

## Test/build signals
- Build signals include successful compilation against current GCC internals and generated GTY support (`gt-m2-m2statement.h`).
- Runtime signals include valid gimple dumps, successful genericization/finalization, and correct emitted control-flow/call trees during frontend compilation.
