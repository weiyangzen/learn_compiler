# Research: sources/cmake/Utilities/cmbzip2/bzip2.c

## Purpose
This file is the upstream `bzip2` command-line front end. It wraps libbzip2 stream operations with platform-specific file handling, command-line parsing, filename/suffix management, metadata preservation, signal handling, and the three top-level user actions: compress, decompress, and integrity test.

## Important APIs/Data Structures
- Global mode and state variables such as `verbosity`, `keepInputFiles`, `smallMode`, `forceOverwrite`, `blockSize100k`, `opMode`, `srcMode`, `exitValue`, and the `inName`/`outName`/`tmpName` buffers drive almost every code path.
- Key worker functions are `compressStream`, `uncompressStream`, and `testStream`, which operate on already-open `FILE*` handles; higher-level wrappers `compress`, `uncompress`, and `testf` handle validation, naming, metadata, and cleanup around those stream operations.
- Utility routines cover integer formatting (`uInt64_*` helpers), file existence and suffix handling (`fileExists`, `hasSuffix`, `mapSuffix`), metadata persistence (`saveInputFileMetaInfo`, `applySavedTimeInfoToOutputFile`, `applySavedFileAttrToOutputFile`), and error exits (`panic`, `ioError`, `crcError`, `configError`).
- The linked-list `Cell` structure and helpers `mkCell`, `snocString`, and `addFlagsFromEnvVar` hold expanded arguments and environment-derived flags before option parsing.

## Control Flow
- `main()` validates basic type sizes, initializes global state, installs crash/signal handlers, derives the program name, imports flags from environment variables `BZIP2` and `BZIP`, and collects CLI arguments into the linked-list argument structure.
- It counts file arguments, infers default source mode (`SM_I2O`, `SM_F2O`, or `SM_F2F`) and operation mode (`OM_Z`, `OM_UNZ`, or `OM_TEST`) from the executable name and flags, then parses short and long options to refine those choices.
- Depending on the final mode, it iterates the argument list and dispatches to `compress()`, `uncompress()`, or `testf()`, with special handling for stdin/stdout mode and accumulated failure flags like `unzFailsExist` or `testFailsExist`.
- `compress()` and `uncompress()` both validate filenames, reject directories or dubious shell-expanded names, manage output naming and overwrite policy, open the correct files/streams, call the lower-level stream worker, preserve timestamps/attributes, and optionally delete the original input.
- At process end, `main()` frees the linked-list argument storage and returns `exitValue`, which may have been raised by earlier error or warning paths via `setExit()`.

## Dependencies
- The file depends on the upstream `bzlib.h` API plus platform C/POSIX headers, with `BZ_UNIX` and `BZ_LCCWIN32` branches selecting the available system calls and path semantics.
- It assumes filename metadata APIs like `stat`, `utime`, `lstat`, `setmode`, and signals behave according to the selected platform macro branch.

## Integration Points
- The file is part of the vendored bzip2 source set brought in by `Utilities/Scripts/update-bzip2.bash`, but it is not compiled into the `cmbzip2` library target listed in `Utilities/cmbzip2/CMakeLists.txt`; it remains as bundled upstream program source.
- Its diagnostics explicitly recommend the companion recovery utility `bzip2recover` when integrity tests fail, so it conceptually integrates with the adjacent `bzip2recover.c` tool.

## Risks
- The implementation relies on extensive global mutable state and platform-specific branches, which makes reentrancy impossible and increases the chance of subtle behavior differences across systems.
- Manual path, suffix, and signal handling code is error-prone, especially around overwrite protection, cleanup after interrupts, and preservation of input metadata.
- Because this is imported third-party program code, local edits can diverge from upstream security or behavior fixes unless vendor updates are kept current.

## Test/Build Signals
- Round-trip compression/decompression tests, terminal-safety checks for stdin/stdout modes, and metadata-preservation behavior are the most relevant runtime signals.
- Integrity-test mode (`-t`) and the distinct failure exit handling for corrupted inputs provide built-in behavioral checks.
