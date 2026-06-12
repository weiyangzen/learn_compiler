# Research: sources/gcc/config/bootstrap-lto-lean.mk

## Purpose
`bootstrap-lto-lean.mk` enables a reduced-scope LTO bootstrap: stage3 gets LTO, and profiled-bootstrap generator/training stages are adjusted to use LTO where needed.

## Important APIs/data structures
Key variables are `STAGE3_CFLAGS += -flto=jobserver`, `override STAGEtrain_CFLAGS := $(filter-out -flto=jobserver, ...)`, `STAGEtrain_GENERATOR_CFLAGS += -flto=jobserver`, `STAGEfeedback_CFLAGS += -flto=jobserver`, `LTO_AR`, `LTO_RANLIB`, `LTO_NM`, `LTO_EXPORTS`, `LTO_FLAGS_TO_PASS`, and `do-compare = /bin/true`.

## Control flow
Including the fragment adds LTO to stage3 and selected profile-training generators, rewrites `STAGEtrain_CFLAGS` to avoid duplicate flags, and points archive tools at the previous stage's LTO-aware wrappers. Compare is disabled with `/bin/true`.

## Dependencies
It depends on host linker-plugin support and on GCC's `gcc-ar`, `gcc-ranlib`, and `gcc-nm` wrappers being available in `prev-gcc`.

## Integration points
This file hooks into bootstrap stage flags and make exports for LTO-enabled archive tools.

## Risks
The fragment explicitly assumes linker plugin support. Because compare is disabled, some stage-equivalence checks are intentionally skipped.

## Test/build signals
Signals are `-flto=jobserver` flags in the intended stages, use of wrapper archive tools, and absence of compare-lto checks.
