# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/self-assign-test-1.c

## Purpose
This source is the positive testcase for the self-assignment detection plugin. It presents several forms of self-assignment that should be diagnosed once the plugin’s SSA-based pass is active.

## Important APIs/Data Structures
`struct Bar` provides field assignments and array/member reference shapes. Global `g`, static local `y`, pointer `bar`, and local `x` create several lvalue patterns. The external behavior under test is the plugin-generated warning text `assigned to itself` or the generic fallback `self-assignment detected`.

## Control Flow
`main` performs a sequence of self-assignments: scalar local initialization from itself, array element self-assignment, global self-assignment, static local self-assignment, and member self-assignment through a pointer. The plugin should inspect the SSA form after optimization and warn on each supported case.

## Dependencies
It depends on the companion plugin `selfassign.cc` being loaded and on optimization (`-O`) so the pass runs after SSA construction as intended. No extra headers are required.

## Integration Points
This source feeds representative assignment patterns into the plugin’s pass. It is especially useful for exercising the plugin’s logic that unwraps SSA temporaries and reconstructs readable non-SSA expressions for diagnostics.

## Risks
One expected warning is marked `xfail`, documenting that array-index expression reconstruction is not always fully supported. Pointer-based cases also assume the plugin compares pure expression structure rather than attempting alias disambiguation.

## Test/Build Signals
Successful behavior is compile-time warnings on the annotated statements, with the array case currently expected only under `xfail`. There is no runtime component.

