# Research: sources/gcc/config/bootstrap-cet.mk

## Purpose
`bootstrap-cet.mk` enables Intel CET control-flow protection across later bootstrap stages.

## Important APIs/data structures
It adds `-fcf-protection` to `STAGE2_CFLAGS`, `STAGE3_CFLAGS`, and `STAGE4_CFLAGS`.

## Control flow
Inclusion simply appends CET flags to stage-specific bootstrap compilation variables.

## Dependencies
It depends on compiler, assembler, and host support for CET-capable code generation.

## Integration points
The fragment is paired with bootstrap stage makefiles and may be used alongside `config/cet.m4` host checks.

## Risks
Unsupported assemblers or hosts will fail later in the build if configure did not gate this configuration correctly. CET can also change generated code and expose stage-compare differences.

## Test/build signals
Compile commands for stages 2 through 4 should show `-fcf-protection`, and successful completion implies CET-capable tooling.
