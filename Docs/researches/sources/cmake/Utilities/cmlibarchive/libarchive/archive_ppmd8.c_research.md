# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_ppmd8.c

## Purpose
Implements the PPMd var.I codec backend used by libarchive for streams encoded with the PPMd8 model.

## Important APIs/data structures
- Operates on `CPpmd8`, which tracks contexts, arena state, range-coder registers, free-list stamps, and probability tables.
- Exported functions include `Ppmd8_Construct`, `Ppmd8_Alloc`, `Ppmd8_Free`, `Ppmd8_Init`, `Ppmd8_RangeDec_Init`, `Ppmd8_DecodeSymbol`, `Ppmd8_RangeEnc_FlushData`, and `Ppmd8_EncodeSymbol` via `__archive_ppmd8_functions`.
- Internal allocator/model helpers include `InsertNode`, `RemoveNode`, `GlueFreeBlocks`, `AllocUnits`, `FreeUnits`, `ExpandTextArea`, `CreateSuccessors`, `ReduceOrder`, `UpdateModel`, and `Rescale`.
- Restore policies are keyed by `RestoreMethod`, notably restart and cut-off modes.

## Control flow
Construction seeds lookup tables and zeroes base pointers. Allocation reserves the arena, and `Ppmd8_Init` prepares the initial model with the selected restore policy. During decoding or encoding, the range coder tracks `Low`, `Range`, and `Code`, while symbol selection walks the current context, possibly escapes to suffix contexts, then updates or rebuilds context chains as needed. Memory pressure is handled by block splitting, gluing, and restore-policy-driven model reduction. Compared with PPMd7, this variant has a single integrated range coder and different context maintenance logic such as `CutOff` and `RemoveBinContexts`.

## Dependencies
- `archive_ppmd8_private.h` and `archive_ppmd_private.h`.
- Standard C library routines like `malloc`, `free`, `memset`, and `assert`.
- Byte-stream callbacks embedded in the shared PPMd abstractions.

## Integration points
Format modules needing PPMdI decoding can call through `__archive_ppmd8_functions`. The file shares common type definitions with PPMd7 but supplies its own algorithm variant, memory discipline, and encode/decode entry points.

## Risks
This file is another dense compression core with custom memory management and complex probabilistic updates. The restore-method logic changes behavior substantially under memory pressure, and even small mistakes can break bitstream compatibility. The implementation also has to preserve behavior across 32-bit and 64-bit pointer/reference modes.

## Test/build signals
Important signals include decompression of known-good PPMd8 samples, round-trip encode/decode tests, low-memory stress, restore-method coverage, and 32-bit versus 64-bit build validation. Because the file exports non-static functions directly, link-time integration with consumers is also a useful signal.

