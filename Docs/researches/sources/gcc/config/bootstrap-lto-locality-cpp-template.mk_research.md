# Research: sources/gcc/config/bootstrap-lto-locality-cpp-template.mk

## Purpose
`bootstrap-lto-locality-cpp-template.mk` enables slim LTO plus locality-oriented partitioning tuned for C++ template heuristics during bootstrap.

## Important APIs/data structures
It adds `-flto=jobserver`, `-frandom-seed=1`, `-fipa-reorder-for-locality`, and `--param=lto-partition-locality-heuristics=cpp_template` to stage2 and stage3, along with related profile/train/feedback flags. It also defines `LTO_AR`, `LTO_RANLIB`, `LTO_NM`, `LTO_EXPORTS`, `LTO_FLAGS_TO_PASS`, `do-compare = .../compare-lto`, and `extra-compare = gcc/lto1$(exeext)`.

## Control flow
The fragment enables LTO and stable random seeds, then specializes the locality heuristic for stage2/stage3 and feedback compilation. LTO-aware binutils wrappers are exported, and compare steps use the LTO-specific compare script with an extra check on `lto1`.

## Dependencies
It depends on linker-plugin-capable hosts, GCC LTO support, `compare-lto`, and prior-stage `gcc-ar`/`gcc-ranlib`/`gcc-nm`.

## Integration points
This is a specialized `BUILD_CONFIG` choice for performance/locality experimentation during bootstrap.

## Risks
Changing LTO partitioning heuristics can alter code layout and expose nondeterminism or host resource issues. It also assumes compare-lto correctly interprets slim-LTO outputs.

## Test/build signals
Signals include stage compile lines with locality flags, invocation of LTO wrapper tools, and compare steps using `contrib/compare-lto` plus `gcc/lto1`.
