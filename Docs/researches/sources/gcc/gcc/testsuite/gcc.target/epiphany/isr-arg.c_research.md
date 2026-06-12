# Research: sources/gcc/gcc/testsuite/gcc.target/epiphany/isr-arg.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/epiphany/isr-arg.c` is a diagnostic-oriented epiphany testcase for isr arg. It intentionally exercises unsupported or suspicious forms so the frontend/backend boundary emits the expected warnings or errors.

## Important APIs/Data Structures
- Defined functions: `isr`.
- GCC attributes affecting ABI or code generation: `interrupt`.

## Control Flow
The source is organized as isolated helper bodies (isr). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
The file depends almost entirely on the GCC testsuite driver and on the named backend being configured with the target features requested by the path and options.

## Integration Points
The main integration point is the Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection. Epiphany interrupt tests couple frontend attribute parsing with backend prologue/branch generation. Diagnostic expectations mean frontend wording and backend validation hooks are observable too.

## Risks
Warning/error tests are brittle with respect to wording changes, diagnostic timing, and parser recovery behavior. Attribute-driven cases rely on both parsing and backend honoring the exact calling-convention or prologue semantics.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- Expected errors: `"interrupt handlers cannot have arguments"`.
- `dg-final` and scan summary: 0 parsed final directive(s), 0 raw assembler scan(s), 0 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 1 error marker(s).
