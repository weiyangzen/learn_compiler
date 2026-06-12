# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/decl-shared-init.c

## Purpose
This NVPTX testsuite file targets target backend code generation. The file is intentionally small and relies on testsuite directives as its primary observable contract.

## Important APIs/Data Structures
Attributes explicitly exercised include `shared`.

## Control Flow
Executable control flow is absent or trivial; the harness primarily observes compilation artifacts instead of runtime behavior.

## Dependencies
Dependencies are minimal: the file mainly relies on the target backend, DejaGNU harness behavior, and compiler-provided builtins or predefined macros.

## Integration Points
The file plugs directly into the NVPTX backend path for target backend code generation. Success is judged through diagnostic matching rather than through a complex user-facing API.

## Risks
Negative tests are sensitive to exact diagnostic wording and parser range checks. The executable body is minimal, so most assurance comes from metadata and codegen checks rather than end-to-end behavior.

## Test/Build Signals
Expected diagnostics: `int var __attribute__((shared)) = 0; /* { dg-error "static initialization .* not supported" }`.
