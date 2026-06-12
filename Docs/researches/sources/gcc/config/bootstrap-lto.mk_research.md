# Research: sources/gcc/config/bootstrap-lto.mk

## Purpose
`bootstrap-lto.mk` enables the standard slim-LTO bootstrap configuration for stage2 and stage3.

## Important APIs/data structures
It adds `-flto=jobserver -frandom-seed=1` to stage2, stage3, profile, train, and feedback flags. It also defines `LTO_AR`, `LTO_RANLIB`, `LTO_NM`, `LTO_EXPORTS`, `LTO_FLAGS_TO_PASS`, `do-compare = .../compare-lto`, and `extra-compare = gcc/lto1$(exeext)`.

## Control flow
The fragment turns on LTO across bootstrap stages, exports previous-stage LTO-aware binutils wrappers, and routes bootstrap comparisons through the LTO-specific compare script with extra validation of `lto1`.

## Dependencies
It depends on host linker-plugin support and the previous-stage `gcc-ar`/`gcc-ranlib`/`gcc-nm` tools.

## Integration points
This is GCC's normal LTO-oriented `BUILD_CONFIG` fragment and integrates tightly with top-level bootstrap rules.

## Risks
LTO bootstraps are resource intensive and can be sensitive to linker-plugin availability or nondeterministic code generation.

## Test/build signals
Signals are LTO flags in stage commands, wrapper-tool exports in make logs, and compare steps invoking `compare-lto`.
