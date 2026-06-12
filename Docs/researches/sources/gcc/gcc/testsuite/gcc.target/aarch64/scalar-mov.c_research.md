# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/scalar-mov.c

## Purpose
- AArch64 target-specific test coverage for `scalar-mov.c`. It centers on top-level functions `foo`.

## Important APIs/Data Structures
- Defined entry points: `foo`

## Control Flow
- Function bodies are straight-line wrappers or small expressions; they exist to trigger specific AArch64 lowering paths and let the harness inspect the generated output.

## Dependencies
- Harness-supplied build flags: `{ dg-options "-g -mgeneral-regs-only" }`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.

## Risks
- The main risk is backend drift: these small targeted cases encode one intended lowering strategy and may need updates when GCC legitimately changes that strategy.

## Test/Build Signals
- DejaGnu directives: `{ dg-do compile }`; `{ dg-options "-g -mgeneral-regs-only" }`
