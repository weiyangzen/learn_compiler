# Research: sources/gcc/gcc/testsuite/gcc.target/epiphany/interrupt.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/epiphany/interrupt.c` is a diagnostic-oriented epiphany testcase for interrupt. It intentionally exercises unsupported or suspicious forms so the frontend/backend boundary emits the expected warnings or errors.

## Important APIs/Data Structures
- Defined functions: `dma0_handler, g, h`.
- GCC attributes affecting ABI or code generation: `interrupt("dma0", interrupt("Vss", interrupt(42`.

## Control Flow
The source is organized as isolated helper bodies (dma0_handler, g, h). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-g"`.

## Integration Points
The main integration point is the Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection. Epiphany interrupt tests couple frontend attribute parsing with backend prologue/branch generation. `dg-final` assembly scans make the emitted textual assembly part of the observable interface. Diagnostic expectations mean frontend wording and backend validation hooks are observable too.

## Risks
Warning/error tests are brittle with respect to wording changes, diagnostic timing, and parser recovery behavior. Attribute-driven cases rely on both parsing and backend honoring the exact calling-convention or prologue semantics.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- `dg-options`: `"-g"`.
- Expected warnings: `"is not \"reset\"", "is not a string constant"`.
- `dg-final` and scan summary: 1 parsed final directive(s), 0 raw assembler scan(s), 1 counted scan(s), 0 negative scan(s), 2 warning marker(s), and 0 error marker(s).
