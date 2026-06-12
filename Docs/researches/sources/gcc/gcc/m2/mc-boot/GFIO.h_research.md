# Research: sources/gcc/gcc/m2/mc-boot/GFIO.h

## Purpose
`GFIO.h` is the public C header for the Modula-2 `FIO` runtime module. It exposes buffered file handle types, standard stream globals, and the full file I/O API consumed by other generated runtime modules.

## Important APIs/data structures
- Defines `FIO_File` as the opaque integer handle type used throughout the runtime.
- Exposes global handles `FIO_StdIn`, `FIO_StdOut`, and `FIO_StdErr`.
- Declares lifecycle calls: `FIO_Exists`, `FIO_OpenToRead`, `FIO_OpenToWrite`, `FIO_OpenForRandom`, and `FIO_Close`.
- Declares buffered/block I/O and text helpers: `FIO_ReadNBytes`, `FIO_ReadAny`, `FIO_WriteNBytes`, `FIO_WriteAny`, `FIO_WriteChar`, `FIO_ReadChar`, `FIO_UnReadChar`, `FIO_WriteLine`, `FIO_WriteString`, `FIO_ReadString`, `FIO_WriteCardinal`, `FIO_ReadCardinal`.
- Declares status/position/metadata helpers: `FIO_IsNoError`, `FIO_IsActive`, `FIO_EOF`, `FIO_EOLN`, `FIO_WasEOLN`, `FIO_GetUnixFileDescriptor`, `FIO_SetPositionFromBeginning`, `FIO_SetPositionFromEnd`, `FIO_FindPosition`, `FIO_GetFileName`, `FIO_getFileName`, `FIO_getFileNameLength`, and `FIO_FlushOutErr`.
- Also declares lowercase wrapper variants (`FIO_exists`, `FIO_openToRead`, `FIO_openToWrite`, `FIO_openForRandom`) that take raw pointer-plus-length arguments instead of bounded C strings.

## Control flow
- The header itself contains no executable logic; its control-flow role is to define the ABI that `GFIO.cc` implements and that dependent runtime modules call.
- The API shape reveals two entry paths: user-facing string-based open calls and lower-level pointer-length wrappers that generated Modula-2 code can invoke directly.
- Explicit flush and seek APIs indicate that consumers are expected to manage descriptor state transitions deliberately rather than relying on implicit synchronization.

## Dependencies
- Includes `config.h`, `system.h`, `<stdbool.h>`, and `GSYSTEM.h`.
- Uses the `EXTERN` macro pattern keyed on `_FIO_C` so the same header serves both declaration and definition builds.

## Integration points
- `GIO.cc` depends on this header for standard streams, buffered character I/O, flushes, and descriptor extraction.
- Any runtime module that needs raw descriptor interoperability, buffered string reads, or file-position control will include this header rather than touching `GFIO.cc` internals.
- The header forms the C ABI boundary between generated Modula-2 runtime code and the file-system implementation.

## Risks
- The integer `FIO_File` abstraction is lightweight but not type-safe; accidental mixing with ordinary integers is easy in C/C++ consumers.
- The lowercase and uppercase open APIs are similar enough to misuse, especially because they take different string representations.
- Error handling is state-based rather than exception-based; consumers that fail to call `FIO_IsNoError` or `FIO_EOF` can mis-handle short reads and failed opens.

## Test/build signals
- Standard include guards, `extern "C"`, and the `EXTERN` pattern show this header is meant for cross-language runtime linkage.
- The breadth of declarations mirrors the large `GFIO.cc` implementation, which is a signal that build coverage depends on broader runtime integration rather than isolated unit tests.
