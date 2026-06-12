# Research: sources/gcc/config/bootstrap-ubsan.mk

## Purpose
`bootstrap-ubsan.mk` enables UndefinedBehaviorSanitizer for later bootstrap stages.

## Important APIs/data structures
It adds `-fsanitize=undefined -DUBSAN_BOOTSTRAP` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and augments `POSTSTAGE1_LDFLAGS` with `-fsanitize=undefined -static-libubsan -DUBSAN_BOOTSTRAP` plus `-B` search prefixes into previous-stage sanitizer directories.

## Control flow
The fragment instruments stage2 and stage3, defines `UBSAN_BOOTSTRAP` for conditional code paths, and adjusts later links so the bootstrap finds its just-built UBSan runtime.

## Dependencies
It depends on UBSan-capable compilers, static `libubsan`, and the bootstrap `libsanitizer` layout.

## Integration points
Selected as a `BUILD_CONFIG`, it plugs into the standard bootstrap stage flag variables and link flags.

## Risks
Sanitizer-enabled bootstraps may expose existing undefined behavior in host tools or the compiler itself, and static runtime availability is required.

## Test/build signals
Signals are `-fsanitize=undefined` and `-DUBSAN_BOOTSTRAP` in build commands plus any resulting UBSan diagnostics during bootstrap execution.
