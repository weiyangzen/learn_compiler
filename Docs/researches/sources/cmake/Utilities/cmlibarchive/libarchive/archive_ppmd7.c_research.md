# Research: sources/cmake/Utilities/cmlibarchive/libarchive/archive_ppmd7.c

## Purpose
Implements the PPMd var.H codec used by libarchive for compression/decompression paths that depend on the 7z-style PPMd7 model and range coder.

## Important APIs/data structures
- Core model state is `CPpmd7`, defined in `archive_ppmd7_private.h`, with memory arena pointers, context stack, probability tables, and free lists.
- Major exported function table: `__archive_ppmd7_functions` exposing construct/alloc/free/init, range-decoder setup, symbol decode, range-encoder setup, and symbol encode.
- Memory-management helpers include `InsertNode`, `RemoveNode`, `SplitBlock`, `GlueFreeBlocks`, `AllocUnits`, `ShrinkUnits`, and `RestartModel`.
- Modeling/update routines include `CreateSuccessors`, `UpdateModel`, `Rescale`, `Ppmd7_MakeEscFreq`, `NextContext`, and the `Ppmd7_Update*` family.
- Range coder helpers support both 7z and RAR decoding modes via different vtables and decode primitives.

## Control flow
Initialization constructs lookup tables (`Units2Indx`, `Indx2Units`, `NS2*`, `HB2Flag`) and allocates a byte arena. `RestartModel` and `Ppmd7_Init` seed the root context and probability tables. Decode and encode operations walk contexts, choose symbols or escape frequencies, and then update the model according to whether the current context is binary, multi-state, or requires successor creation and order fallback. The custom allocator manages variable-sized context/state blocks from the shared arena using free lists and occasional block gluing. Range decode paths normalize code/range values and dispatch through function pointers so the same symbol decoder can work with either 7z or RAR range-coder conventions.

## Dependencies
- `archive_ppmd7_private.h` and `archive_ppmd_private.h` for types, interfaces, and shared macros.
- Standard `malloc`, `free`, and `memset`.
- Byte-stream callbacks `IByteIn`/`IByteOut` supplied by higher-level archive read/write code.

## Integration points
This file is a low-level codec backend. Libarchive format modules that decode PPMd7-compressed payloads can bind to the exported function table instead of directly naming every symbol. It shares common PPMd types with the PPMd8 implementation but maintains its own model variant and range coder behavior.

## Risks
The code is algorithmically dense and pointer-heavy, with custom arena allocation, offset-versus-pointer duality under `PPMD_32BIT`, and multiple subtly different update paths. Bugs here are likely to manifest as silent corruption, decoder desynchronization, or memory-safety issues. Compatibility with both 7z and RAR range decoders adds another axis of fragility.

## Test/build signals
Strong signals include round-trip encode/decode tests, corpus decompression tests for known PPMd7 streams, allocator stress around low-memory sizes, compatibility checks for both 7z and RAR range-decoder setups, and builds on 32-bit and 64-bit targets to exercise the offset/pointer abstraction.

