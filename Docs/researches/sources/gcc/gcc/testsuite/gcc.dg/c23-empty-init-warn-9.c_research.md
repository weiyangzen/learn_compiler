# Research: sources/gcc/gcc/testsuite/gcc.dg/c23-empty-init-warn-9.c

## Purpose
Test that C23 warnings are only produced (when enabled for structs and unions) about initializers that might not zero padding bits of structs (when configured to only zero padding bits of unions). Expected results are different from GNU11 because empty initializers zero padding bits. This is a runtime-backed `c23` test, so success depends on both front-end acceptance and the executable checks embedded in the file.

## Important APIs/Data Structures
- Key functions or symbols touched by the file: `main`.
- Named data structures: `struct A`, `struct B`, `struct C`, `struct D`, `struct E`, `union U`, `union V`, `struct F`.

## Control Flow
The executable path is centered on `main`, which checks front-end results at runtime and aborts immediately on any mismatch.

## Dependencies
The translation unit is largely self-contained and depends mostly on core language parsing rather than external headers. Build-time dependencies come from standard-mode and warning/optimization flags such as `-std=c23`, `-Wzero-init-padding-bits=all`, `-fzero-init-padding-bits=unions`.

## Integration Points
The file integrates with the GCC testsuite harness through `dg-do run` and is intentionally bound to `c23` semantics. Diagnostic matching is part of the contract via 1 expected warning annotations.

## Risks
Diagnostic expectations match message text, so front-end wording changes can fail the test without a real semantic regression.

## Test/Build Signals
- Primary mode: `run`.
- Declared options: `-std=c23 -Wzero-init-padding-bits=all -fzero-init-padding-bits=unions`.
- Diagnostic contract: 1 warning annotations.
- Runtime entry point present: `main`.
