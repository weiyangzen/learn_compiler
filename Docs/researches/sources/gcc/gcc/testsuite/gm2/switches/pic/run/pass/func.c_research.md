# Research: sources/gcc/gcc/testsuite/gm2/switches/pic/run/pass/func.c

## Purpose
This tiny C helper exercises function-pointer calls in the GNU Modula-2 PIC runtime tests. It provides a minimal static-to-static indirect call pattern that should remain valid when position-independent code is generated.

## Important APIs/Data Structures
- Static function `test`.
- Static function pointer `p`.
- Static helper `foo` that assigns `p = test` and calls through it.

## Control Flow
- `foo` stores the address of `test` into the static function pointer.
- `foo` immediately invokes `p()`.
- There is no externally visible entrypoint in this file; the surrounding harness likely links or inspects it as a compilation unit.

## Dependencies
- Pure C with no includes or external symbols.
- Depends on the PIC test harness to compile this unit under the desired options.

## Integration Points
- Tests low-level code generation around local function addresses and indirect calls.
- Useful as a control case for the more complex `func2.c` variant that mixes linkage classes.

## Risks
- Because everything is `static`, dead-code elimination or unused-function handling could affect the emitted shape if the harness only compiles and does not call it.
- The file’s semantics are trivial; most value comes from backend codegen rather than C behavior.

## Test/Build Signals
- Directory `pic/run/pass` indicates the object should build and execute/link correctly under PIC settings.
- The expected signal is absence of relocation or call-through-pointer issues.
