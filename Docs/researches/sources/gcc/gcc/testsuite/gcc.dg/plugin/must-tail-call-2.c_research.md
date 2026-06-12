# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/must-tail-call-2.c

## Purpose
This negative testcase enumerates call sites that the must-tail-call plugin should force GCC to reject. It verifies the compiler emits `cannot tail-call` errors when the plugin marks ineligible calls as must-tail.

## Important APIs/Data Structures
The file defines several scenarios: returning a struct from `returns_struct`, passing an uninitialized local `struct box` by value, calling `setjmp`, calling a nested function, and calling through a volatile function pointer. The plugin `must_tail_call_plugin.cc` marks all non-`main` calls as must-tail.

## Control Flow
`test_1` returns a field from a temporary struct-return call, `test_2_caller` passes a local aggregate by value, `test_3` calls `setjmp`, and `test_4` calls a nested function; each is annotated to expect `cannot tail-call` errors. `test_5` performs an indirect volatile function-pointer call and intentionally has no expected error, acting as a coverage boundary.

## Dependencies
The file depends on the same tail-call target support and plugin setup as the positive testcase. It also enables nested functions via `-Wno-pedantic` and adds `-fdelayed-branch` on SPARC targets.

## Integration Points
This source drives front-end and middle-end tail-call eligibility checks after the plugin forcibly sets the `must tail` flag. It complements the plugin implementation by covering multiple rejection reasons in one translation unit.

## Risks
Tail-call eligibility diagnostics can change wording or granularity across GCC revisions, which would affect the `dg-error` expectations. The lack of an expected diagnostic for `test_5` also means behavior there is only implicitly documented.

## Test/Build Signals
The build signal is the presence of `cannot tail-call:` errors on the annotated callsites and otherwise successful compilation of the translation unit as a negative test. No runtime execution is required here.

