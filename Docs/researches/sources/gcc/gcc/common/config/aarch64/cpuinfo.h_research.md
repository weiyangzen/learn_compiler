# Research: sources/gcc/gcc/common/config/aarch64/cpuinfo.h

## Purpose
This header defines the AArch64 runtime CPU-feature enumeration used by libgcc feature detection and function multiversioning support.

## Important APIs/Data Structures
Its main data structure is `enum CPUFeatures`, which enumerates architectural capabilities such as `FEAT_RNG`, `FEAT_LSE`, `FEAT_SVE`, `FEAT_SME`, `FEAT_MOPS`, plus reserved slots and the marker values `FEAT_EXT` and `FEAT_INIT`.

## Control Flow
There is no executable control flow here. The file is a stable symbolic mapping from feature names to integer identifiers.

## Dependencies
The comments establish an important external dependency: the enum values are expected to match LLVM compiler-rt's corresponding AArch64 feature enum for compatibility between compilers and runtimes.

## Integration Points
The header is consumed by libgcc runtime detection and by the AArch64 function-multiversioning implementation mentioned in `aarch64.cc`. Any code that serializes or interprets runtime feature bits depends on this numbering.

## Risks
The main risk is enum drift. Reordering entries, repurposing reserved slots, or diverging from LLVM's value assignments would break cross-runtime compatibility and multiversion dispatch assumptions.

## Test/Build Signals
This is a header-only contract, so the main signals are successful compilation of runtime users and passing multiversioning or builtin CPU-feature tests that assume stable feature identifiers.
