# Research: sources/gcc/gcc/testsuite/gcc.target/msp430/function-attributes-4.c

## Purpose
Check that the foo interrupt vectors aren't actually removed. Check that the out-of-range interrupt vectors aren't actually removed. Check that warnings are emitted when attributes are used incorrectly and that attributes are interpreted correctly whether leading and trailing underscores are used or not. The active entry points are `fn1`.

## Important APIs/Data Structures
Defined functions: `fn1`. Attributes explicitly exercised include `naked`, `reentrant`, `critical`, `interrupt`, `interrupt("foo1"`, `interrupt__("foo2"`, `interrupt(65`, `interrupt__(100`. Representative backend artifacts include `__interrupt_vector_foo`, `__interrupt_vector_65`, `__interrupt_vector_100`.

## Control Flow
`fn1` follows a short straight-line path so the target-specific lowering stays easy to match with testsuite directives.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the MSP430 backend path for interrupt attribute handling and ISR code generation. Success is judged through assembler-visible patterns such as `__interrupt_vector_foo`, `__interrupt_vector_65`, `__interrupt_vector_100`, diagnostic matching rather than through a complex user-facing API.

## Risks
Assembler regex checks can fail on harmless formatting or scheduling changes even when semantics remain correct. Negative tests are sensitive to exact diagnostic wording and parser range checks.

## Test/Build Signals
Mode: { dg-do compile }. Final checks: `{ dg-final { scan-assembler-times "__interrupt_vector_foo" 2 } }`, `{ dg-final { scan-assembler "__interrupt_vector_65" } }`, `{ dg-final { scan-assembler "__interrupt_vector_100" } }`. Expected diagnostics: `{ /* { dg-warning "ignoring attribute 'reentrant' because it conflicts with attribute 'naked'" }`, `{ /* { dg-warning "ignoring attribute 'naked' because it conflicts with attribute 'reentrant'" }`, `{ /* { dg-warning "ignoring attribute 'reentrant' because it conflicts with attribute 'critical'" }`, `{ /* { dg-warning "ignoring attribute 'critical' because it conflicts with attribute 'reentrant'" }`, `{ /* { dg-warning "ignoring attribute 'naked' because it conflicts with attribute 'critical'" }`, `{ /* { dg-warning "ignoring attribute 'critical' because it conflicts with attribute 'naked'" }`.
