# Research: sources/gcc/gcc/testsuite/jit.dg/test-link-section-assembler.c
## Purpose
Checks that libgccjit can assign a custom linker section to a global and preserve it in assembler output.

## Important APIs/Data Structures
The key objects are an exported global `foo` and a trivial exported `main`. The important API is `gcc_jit_lvalue_set_link_section`, plus normal function/block creation APIs.

## Control Flow
`create_code` creates integer global `foo`, tags it with section name `.my_section`, then emits a `main` that returns zero so the translation unit is complete. There is no runtime verifier; the test relies on compile-to-file mode.

## Dependencies
Depends on `libgccjit.h` and `harness.h`. The harness is configured with `TEST_COMPILING_TO_FILE`, assembler output kind, and a fixed output filename.

## Integration Points
This integrates with the dejagnu-side assembler scanners rather than JIT execution, so it specifically exercises backend metadata propagation into textual assembly.

## Risks
Backend-specific emission rules can drop or rename section directives, especially across object formats. This test would also catch regressions where variable metadata is ignored during lowering.

## Test/Build Signals
The dejagnu directives require that the assembler file be created and that it contain a `.section` directive mentioning `.my_section`.
