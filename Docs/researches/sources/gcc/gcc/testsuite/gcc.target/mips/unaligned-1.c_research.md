# Research: sources/gcc/gcc/testsuite/gcc.target/mips/unaligned-1.c

## Purpose
Test to make sure we produce the unaligned load/store for both 64bit and 32bits sized accesses. The active entry points are `sd`.

## Important APIs/Data Structures
Defined functions: `sd`. Important types or tagged objects: `s`. Attributes explicitly exercised include `packed`. Representative backend artifacts include `sdl`, `sdr`, `ldl`, `ldr`.

## Control Flow
`sd` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Option-sensitive behavior is driven by `{ dg-options "isa_rev<=5 -mgp64" }`. Execution coverage is gated by `{ dg-skip-if "code quality test" { *-*-* } { "-O0" } { "" } }`.

## Integration Points
The file plugs directly into the MIPS backend path for unaligned access expansion. Success is judged through assembler-visible patterns such as `sdl`, `sdr`, `ldl` rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Skip and xfail guards intentionally narrow coverage, so the file may miss regressions outside the targeted configuration.

## Test/Build Signals
Options: { dg-options "isa_rev<=5 -mgp64" }. Guards: { dg-skip-if "code quality test" { *-*-* } { "-O0" } { "" } }. Final checks: `{ dg-final { scan-assembler-times "\tsdl\t" 1 } }`, `{ dg-final { scan-assembler-times "\tsdr\t" 1 } }`, `{ dg-final { scan-assembler-times "\tldl\t" 1 } }`, `{ dg-final { scan-assembler-times "\tldr\t" 1 } }`, `{ dg-final { scan-assembler-times "\tswl\t" 1 } }`, `{ dg-final { scan-assembler-times "\tswr\t" 1 } }`, `{ dg-final { scan-assembler-times "\tlwl\t" 1 } }`, `{ dg-final { scan-assembler-times "\tlwr\t" 1 } }`.
