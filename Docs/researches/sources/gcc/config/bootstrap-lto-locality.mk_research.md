# Research: sources/gcc/config/bootstrap-lto-locality.mk

## Purpose
`bootstrap-lto-locality.mk` enables slim LTO and locality-aware partition reordering for bootstrap stages.

## Important APIs/data structures
It adds `-flto=jobserver -frandom-seed=1 -fipa-reorder-for-locality` to stage2 and stage3, sets matching profile/train/feedback flags, exports `LTO_*` wrapper-tool variables, and defines `do-compare = .../compare-lto` with `extra-compare = gcc/lto1$(exeext)`.

## Control flow
Inclusion modifies stage flags for deterministic LTO with locality reordering, routes archive operations through LTO-aware wrappers, and enables LTO-specific compare behavior.

## Dependencies
It depends on host linker-plugin support, GCC LTO infrastructure, previous-stage wrapper tools, and the `compare-lto` script.

## Integration points
Used as a `BUILD_CONFIG` fragment for LTO/locality bootstrap testing.

## Risks
LTO plus locality transformations increase memory and link complexity. Any mismatch in wrapper-tool discovery or compare-lto expectations can derail the bootstrap.

## Test/build signals
Signals are stage flags containing `-fipa-reorder-for-locality`, wrapper-tool exports, and compare-lto execution including `lto1`.
