# Research: sources/gcc/gcc/common/config/loongarch/cpu-features.h

## Purpose
This header defines LoongArch runtime feature identifiers used for CPU feature detection and likely function multiversioning support.

## Important APIs/Data Structures
The main items are `typedef unsigned long long loongarch_fmv_feature_mask` and `enum CPUFeatures`, which currently names `FEAT_LA64`, `FEAT_UAL`, `FEAT_LSX`, `FEAT_LASX`, `FEAT_FRECIPE`, `FEAT_DIV32`, `FEAT_LAM_BH`, `FEAT_LAMCAS`, `FEAT_SCQ`, `FEAT_LD_SEQ_SA`, plus the reserved markers `FEAT_EXT` and `FEAT_INIT`.

## Control Flow
There is no executable control flow; the file is a symbolic numbering contract.

## Dependencies
The header depends on downstream runtime and FMV code interpreting the same feature numbering and bitmask width.

## Integration Points
Any LoongArch builtin CPU-feature query or runtime dispatch path will consume this enum and the associated feature mask type.

## Risks
Because the file was introduced recently and is compact, the main risk is future incompatible expansion. Existing numbering must stay stable once runtime users depend on it.

## Test/Build Signals
Signals are indirect: successful compilation of LoongArch runtime feature users and passing CPU-feature or multiversioning tests that rely on stable enum values.
