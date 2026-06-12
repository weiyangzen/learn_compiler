# Research: sources/gcc/gcc/testsuite/gcc.target/mips/fuse-caller-save.h

## Purpose
Defines the small call graph used by the MIPS `-fipa-ra` caller-save fusion tests. The including source selects the `ATTRIBUTE` macro, and this header supplies `bar`, `foo`, and `main` so the backend can be checked for stack-save elimination or compression-sensitive behavior.

## Important APIs/Data Structures
Target-facing attributes or type annotations: `noinline`. Defined functions: `__attribute__`, `main`. Key file-scope objects or value carriers: `x`.

## Control Flow
Control flow is a short call chain. `main` calls `foo`, `foo` computes `y + bar(y)`, and `bar` returns `x + 3`; the observable behavior is simple by design so the backend's save/restore and register-allocation decisions remain easy to inspect.

## Dependencies
The file depends primarily on GCC's testsuite harness and the selected target backend; there are no additional in-scope project dependencies.

## Integration Points
Included by the `fuse-caller-save*.c` drivers, which define `ATTRIBUTE` before inclusion. The header therefore acts like a parameterized template whose exact emitted code depends on the including file's attributes and options.

## Risks
The dominant risk is backend-output drift: these tests are intentionally tiny, so equivalent code-generation changes can require expectation updates.

## Test/Build Signals
The primary build signal is whether GCC accepts the source under the encoded target options without unexpected diagnostics.
