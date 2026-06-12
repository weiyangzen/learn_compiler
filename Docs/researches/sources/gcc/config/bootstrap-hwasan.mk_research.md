# Research: sources/gcc/config/bootstrap-hwasan.mk

## Purpose
`bootstrap-hwasan.mk` enables HardwareAddressSanitizer during later bootstrap stages.

## Important APIs/data structures
It adds `-fsanitize=hwaddress --param hwasan-random-frame-tag=0` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and appends matching `POSTSTAGE1_LDFLAGS` plus `-static-libhwasan` and `-B` runtime lookup prefixes.

## Control flow
The fragment instruments stage2 and stage3 with HWASan, disables random frame tags to avoid nondeterministic bootstrap comparisons, and ensures later links resolve against the previous stage's sanitizer libraries.

## Dependencies
It depends on HWASan-capable targets, compiler support, static `libhwasan`, and the bootstrap libsanitizer directory layout.

## Integration points
Included through `BUILD_CONFIG`, it modifies the same stage variables used by GCC's top-level bootstrap rules.

## Risks
The comments call out one concrete risk already: random frame tags break an autoconf stack-growth probe and can create compare diffs in `libiberty/alloca.c`. More generally, HWASan support is target-limited.

## Test/build signals
Signals include `-fsanitize=hwaddress` flags in bootstrap commands, use of `-static-libhwasan`, and sanitizer crash reports if instrumented stages detect memory errors.
