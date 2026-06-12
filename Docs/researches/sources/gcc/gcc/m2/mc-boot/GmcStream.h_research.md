# Research: sources/gcc/gcc/m2/mc-boot/GmcStream.h

## Purpose
`GmcStream.h` declares the fragment-stream assembly API used to build one output file from multiple intermediate fragments.

## Important APIs/Data Structures
- `mcStream_openFrag(unsigned int id)` returns an open fragment file.
- `mcStream_setDest(FIO_File f)` registers the final destination stream.
- `mcStream_combine(void)` concatenates fragments into the destination and returns that file handle.
- `mcStream_removeFiles(void)` deletes tracked fragment files.

## Control Flow
The header is declaration-only. Callers are expected to open fragment IDs, write through the returned files, set a destination, then call `combine`.

## Dependencies
It depends on `GFIO.h` and the standard generated support headers.

## Integration Points
This is the public boundary between emitters that want segmented output and the temp-file management implemented in `GmcStream.cc`.

## Risks
The contract warns that callers should not close fragment files themselves, so misuse can break `combine`. It also says nothing about whether the module can be reused after one combine cycle, leaving lifecycle details implicit.

## Test/Build Signals
Successful linkage with `GmcStream.cc` is the basic build signal. Runtime validation should cover fragment ordering, cleanup, and destination setup.
