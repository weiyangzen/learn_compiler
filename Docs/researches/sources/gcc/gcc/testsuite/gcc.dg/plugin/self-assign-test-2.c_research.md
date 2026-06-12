# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/self-assign-test-2.c

## Purpose
This negative testcase verifies that the self-assignment plugin honors its `disable` argument. The same self-assignment patterns as test 1 are present, but no warnings should be emitted.

## Important APIs/Data Structures
The source reuses `struct Bar`, global `g`, static local `y`, pointer `bar`, and local `x`. The relevant external interface is the plugin argument `-fplugin-arg-selfassign-disable`.

## Control Flow
`main` performs the same set of self-assignments as `self-assign-test-1.c`. The difference is entirely in plugin configuration: the pass should not be registered, so the source should compile without the plugin’s warnings.

## Dependencies
It depends on `selfassign.cc` being available and on the testsuite loading it with the `disable` argument. Optimization remains enabled via `-O`.

## Integration Points
This test validates plugin argument parsing and conditional pass registration rather than the warning logic itself. It pairs directly with the positive test to prove the control knob works.

## Risks
If the plugin starts registering the pass unconditionally or misparses arguments, this test will fail. Because the source still contains self-assignments, any unrelated front-end warning of similar wording could also interfere.

## Test/Build Signals
The build should produce no self-assignment warnings at the annotated sites. Each is guarded by `dg-bogus`, making silence the expected signal.

