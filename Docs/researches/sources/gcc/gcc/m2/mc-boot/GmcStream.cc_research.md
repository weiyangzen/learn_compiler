# Research: sources/gcc/gcc/m2/mc-boot/GmcStream.cc

## Purpose
`GmcStream.cc` assembles an output file from numbered temporary fragments. Producers can open fragment files independently, then ask the module to concatenate them in index order into one destination stream.

## Important APIs/Data Structures
- Global state: `listOfFiles` tracks temp paths, `frag` maps fragment IDs to `FIO_File *`, `destFile` stores the output handle, and `seenDest` records whether a destination was configured.
- Public APIs: `mcStream_openFrag`, `mcStream_setDest`, `mcStream_combine`, and `mcStream_removeFiles`.
- Helpers: `removeLater`, `removeNow`, `createTemporaryFile`, and `copy`.

## Control Flow
`_M2_mcStream_init` creates the temp-file list and index. `openFrag` builds a `/tmp/frag-<pid>-<id>.frag` path, opens it for writing, stores the handle in `frag`, and returns the still-open file to the caller. `setDest` records the final output stream. `combine` refuses to run until `seenDest` is true, then iterates fragments with `Indexing_ForeachIndiceInIndexDo(copy)`, where `copy` closes each write handle, reopens the temp file for reading, streams bytes into `destFile`, and finally `removeFiles` unlinks all temp paths.

## Dependencies
The file depends on `GFIO`/`GSFIO` for file operations, `GIndexing` for ordered fragment storage, `Galists` for temp-path tracking, `GFormatStrings`/`GDynamicStrings` for filename construction, libc wrappers for `getpid`, `unlink`, `printf`, and `exit`, and `GM2RTS` for fatal halts.

## Integration Points
This module is useful for code generation paths that emit separate sections out of order and need a deterministic merge step later. It abstracts away temp-file naming and concatenation while letting callers write fragments through plain `FIO_File` handles.

## Risks
Temp filenames are predictable and only keyed by pid and fragment id, so reusing an id in one process can overwrite an earlier fragment. The module never frees the heap-allocated `FIO_File *` wrappers stored in `frag`, and `removeFiles` unlinks temp paths but does not clear `frag` or reset `seenDest`. Write errors during `copy` are not checked after `FIO_WriteNBytes`, so output truncation can go unnoticed.

## Test/Build Signals
The file is generated and initialized through `_M2_mcStream_init/_fini`. Good verification signals are fragment-order tests, missing-destination failure cases, temp-file cleanup checks, and repeated-combine scenarios that exercise state reuse.
