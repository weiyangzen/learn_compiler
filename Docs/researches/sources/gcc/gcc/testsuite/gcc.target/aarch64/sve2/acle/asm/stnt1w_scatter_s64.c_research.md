# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/stnt1w_scatter_s64.c

## Purpose
This file verifies that the scatter-form ACLE intrinsic family behind `stnt1w_scatter_s64` lowers to the expected `stnt1w` encoding, exercising vector-base addressing plus offset and index variants for the element type named by the file.

## Important APIs/Data Structures
- Test macros: `TEST_STORE_SCATTER_SZ`, `TEST_STORE_SCATTER_ZS` synthesize the functions whose bodies are regex-checked.
- ACLE entry points: `svstnt1w_scatter`, `svstnt1w_scatter_index`, `svstnt1w_scatter_offset`, `svstnt1w_scatter_s64index_s64`, `svstnt1w_scatter_s64offset_s64`, `svstnt1w_scatter_u64base_index_s64`, `svstnt1w_scatter_u64base_offset_s64`, `svstnt1w_scatter_u64base_s64`, `svstnt1w_scatter_u64index_s64`, `svstnt1w_scatter_u64offset_s64`. These include base-vector, scalar offset, scalar index, and vector offset/index spellings.
- Data model: one data vector, one vector of base addresses or indices, `p0` predicate gating, and scalar immediates or `x0` as the extra address term.

## Control Flow
The file proceeds as a sequence of scatter-store cases. Each macro-generated function has a leading comment that describes the exact body shape expected by `check-function-bodies`. The progression is base-vector addressing, scalar offset forms, scalar index forms, then vector offset or vector index overloads where applicable. The instruction pattern remains `stnt1w`, while the surrounding moves or shifts prove how the frontend and backend scale offsets for the chosen element size.

## Dependencies
- `#include "test_sve_acle.h"` supplies the `TEST_*` macros and the check harness symbols used throughout the file.
- Several scatter tests explicitly skip `-DSTREAMING_COMPATIBLE`, showing that these forms are not expected in that streaming-compatible configuration.

## Integration Points
The file integrates the ACLE scatter-store API with the address-lowering rules in the AArch64 backend. It is especially sensitive to how GCC scales scalar indices, preserves vector-base addressing, and chooses between direct immediates, `mov`-materialized constants, and shifted registers before issuing the final scatter store.

## Risks
- The tests are regex-based assembly checks, so harmless instruction scheduling or address-canonicalization changes can force updates even when semantics stay correct.
- Boundary immediates such as the largest accepted scaled displacement are baked into the file; backend changes around folding or materialization could flip which cases use direct addressing versus temporary registers.

## Test/Build Signals
- `check-function-bodies` is the decisive signal: passing means each generated function body matched the expected regex for the opcode sequence.
- The skip directive for `STREAMING_COMPATIBLE` is itself a signal that this source is not meant to pass in that alternate compilation mode.
