# Research: sources/gcc/gcc/testsuite/gcc.dg/comp-goto-2.c

## Purpose
Exercises GNU computed goto and label-address semantics under different warning modes, including valid extensions, pedantic diagnostics, and invalid non-pointer operands.

## Important APIs/Data Structures
Defined functions: `f`. GNU label addresses (`&&label`) and computed goto (`goto *p`) are the decisive extension APIs, with `void *` used as the nominal transport type.

## Control Flow
Each function either forms a label address, jumps through it, dereferences it incorrectly, or feeds computed goto a non-pointer operand. Parsing and type checking determine the outcome immediately.

## Dependencies
Primary DejaGnu controls: `dg-do compile, dg-options "-pedantic", dg-require-effective-target indirect_jumps, dg-require-effective-target label_values, dg-warning "taking the address of a label is non-standard", dg-warning "ISO C forbids 'goto \\*expr;'"`. Valid computed-goto variants depend on `indirect_jumps` and `label_values` support from the target backend.

## Integration Points
Integrates with the C front end's parser, type checker, constant-expression evaluator, and warning/error emission paths. The file's inline `dg-error`, `dg-warning`, or `dg-bogus` directives are the contract with the testsuite harness.

## Risks
GNU extension handling is split between parsing, typing, and pedantic policy. Changes in any one stage can accidentally accept invalid operands or emit the wrong extension class.

## Test/Build Signals
Compile-only test. Key options: `dg-options "-pedantic"`.
