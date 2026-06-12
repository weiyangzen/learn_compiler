# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/must-tail-call-1.c

## Purpose
This source is the positive execution test for the must-tail-call plugin. It checks that a normal direct call marked by the plugin as `CALL_EXPR_MUST_TAIL_CALL` still compiles and executes correctly when tail-call optimization is available.

## Important APIs/Data Structures
The code defines `callee`, `caller`, `main`, and uses `abort` for runtime failure reporting. The important external component is `must_tail_call_plugin.cc`, which marks non-`main` call expressions as must-tail at `PLUGIN_PRE_GENERICIZE` time.

## Control Flow
`caller` returns `callee(i + 1)`, which should be a valid must-tail call in this simple scalar-return case. `main` invokes `caller(5)` and aborts unless the result is `36`, proving semantics remain intact after the plugin-induced tail-call requirement.

## Dependencies
The file depends on the target supporting tail calls via `{ target tail_call }` and on plugin loading in the surrounding testsuite configuration. SPARC targets add `-fdelayed-branch` to keep the backend configuration appropriate.

## Integration Points
This is the positive counterpart to `must-tail-call-2.c`. It supplies straightforward code that the plugin can annotate without causing front-end errors, giving end-to-end coverage that the plugin does not over-constrain valid cases.

## Risks
Because it is a runtime test, backend or optimization changes that inhibit tail-call formation on supported targets could break it even if the plugin marking logic is unchanged. The file itself does not mention the plugin directly, so its usefulness depends on the testsuite harness loading the plugin.

## Test/Build Signals
The test compiles for `tail_call` targets and then runs. Success means no compile-time error about tail calls and no runtime call to `abort`; the result must be `36`.

