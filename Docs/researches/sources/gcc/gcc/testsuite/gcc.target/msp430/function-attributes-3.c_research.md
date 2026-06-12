# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/function-attributes-3.c

## Purpose
This MSP430 testsuite file targets interrupt attribute handling and ISR code generation. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Attributes explicitly exercised include `interrupt("nmi"`, `weak`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Expected diagnostics: `} /* { dg-error "argument to interrupt attribute is unsupported for weak functions" }`.
