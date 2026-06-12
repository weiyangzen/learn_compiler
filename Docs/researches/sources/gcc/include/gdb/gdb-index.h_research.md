# Research: sources/gcc/include/gdb/gdb-index.h

## Purpose
This header publishes the bit-level layout of `.gdb_index` symbol/CU reference entries so tools other than GDB, such as `readelf`, can build or decode the section consistently.

## Important APIs/data structures
The only data type is `gdb_index_symbol_kind`, an enum encoding published symbol categories: none, type, variable, function, other, and three reserved unused values. The rest of the API is macro-based field extraction and insertion over a 32-bit packed value. Bit 31 stores static-vs-global (`GDB_INDEX_SYMBOL_STATIC_*`), bits 28-30 store kind (`GDB_INDEX_SYMBOL_KIND_*`), bits 24-27 are reserved, and bits 0-23 store the CU index (`GDB_INDEX_CU_*`). Setter macros OR encoded values into an existing word.

## Control flow
There is no runtime state machine; callers construct or decode packed CU-reference words using the macros. The comments define an important compatibility rule: if the kind field is zero, all other attribute bits must also be zero, preserving semantics for older indices that had no extra attribute bits.

## Dependencies
This header is self-contained and relies only on ordinary integer operations and the consumer choosing a sufficiently wide integral type for the packed value.

## Integration points
It is a format contract between GDB and any producer/consumer of `.gdb_index`. Index builders can encode symbol kind and storage class, while readers can extract those fields without depending on GDB internals.

## Risks
The setter macros only OR in new field values; they do not clear existing bits first. Callers must initialize or mask target words correctly before setting fields or risk preserving stale data. The 24-bit CU index also imposes a hard representable limit unless future format revisions repurpose reserved bits.

## Test/build signals
The comments emphasize backward compatibility and published format stability. Good validation should cover packing/unpacking round trips, reserved-bit preservation, and correct behavior for the all-zero legacy-compatible case. Since the macros encode a file format, regression tests around binary output are more important than ordinary compile-only checks.
