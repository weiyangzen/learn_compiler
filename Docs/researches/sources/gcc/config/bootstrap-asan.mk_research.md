# Research: sources/gcc/config/bootstrap-asan.mk

## Purpose
`bootstrap-asan.mk` enables AddressSanitizer instrumentation during later bootstrap stages so the compiler can be self-host-tested under ASan.

## Important APIs/data structures
Key settings are `ASAN_OPTIONS=detect_leaks=0:use_odr_indicator=1`, `STAGE2_CFLAGS += -fsanitize=address`, `STAGE3_CFLAGS += -fsanitize=address`, and `POSTSTAGE1_LDFLAGS += -fsanitize=address -static-libasan ...` with `-B` search prefixes into the previous stage's `libsanitizer` outputs.

## Control flow
The fragment exports runtime ASan options, adds sanitizer instrumentation to stage2 and stage3 compilations, and adjusts post-stage1 link flags so bootstrap tools find the just-built sanitizer runtimes.

## Dependencies
It depends on GCC sanitizer support, static `libasan`, and the bootstrap directory layout under `prev-$(TARGET_SUBDIR)/libsanitizer`.

## Integration points
Included through `BUILD_CONFIG`, it modifies stage flags that top-level bootstrap rules use while building host tools.

## Risks
Sanitizer bootstraps are sensitive to runtime availability and false positives. Leak detection is explicitly disabled, implying known incompatibility with bootstrap execution patterns.

## Test/build signals
Signals are stage2/stage3 compile lines containing `-fsanitize=address`, linker lines carrying `-static-libasan`, and sanitizer diagnostics if the compiler trips memory errors during bootstrap.
