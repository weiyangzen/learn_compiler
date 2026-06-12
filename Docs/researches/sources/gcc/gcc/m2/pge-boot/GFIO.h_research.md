# Research: sources/gcc/gcc/m2/pge-boot/GFIO.h

## Purpose
`GFIO.h` is the public interface for the generated GNU Modula-2 buffered file I/O runtime. It declares the file-handle type, standard stream globals, open/close helpers, buffered and direct data movement operations, state queries, random-access positioning, and file-name accessors.

## Important APIs/Data Structures
- Public file handle type is `typedef unsigned int FIO_File;`.
- Global standard handles are `FIO_StdIn`, `FIO_StdOut`, and `FIO_StdErr`.
- File lifecycle APIs: `FIO_IsNoError`, `FIO_IsActive`, `FIO_Exists`, `FIO_OpenToRead`, `FIO_OpenToWrite`, `FIO_OpenForRandom`, `FIO_Close`.
- Lower-level filename-pointer variants exist alongside the array-copy variants: `FIO_exists`, `FIO_openToRead`, `FIO_openToWrite`, `FIO_openForRandom`.
- Data APIs cover both bulk and character paths: `FIO_ReadNBytes`, `FIO_ReadAny`, `FIO_WriteNBytes`, `FIO_WriteAny`, `FIO_ReadChar`, `FIO_UnReadChar`, `FIO_ReadString`, `FIO_WriteChar`, `FIO_WriteLine`, `FIO_WriteString`, `FIO_ReadCardinal`, `FIO_WriteCardinal`.
- Position and metadata APIs: `FIO_GetUnixFileDescriptor`, `FIO_SetPositionFromBeginning`, `FIO_SetPositionFromEnd`, `FIO_FindPosition`, `FIO_GetFileName`, `FIO_getFileName`, `FIO_getFileNameLength`, `FIO_FlushOutErr`.
- State-query APIs distinguish file completion and line state: `FIO_EOF`, `FIO_EOLN`, and `FIO_WasEOLN`.

## Control Flow
- Interface-level usage is structured as open/preexisting handle -> read/write operations -> optional EOF/EOLN/status checks -> optional seek/name queries -> close or flush.
- The header exposes two data-movement styles:
  - `ReadNBytes` / `WriteNBytes` for direct large transfers.
  - `ReadAny` / `WriteAny` / `ReadChar` / `WriteChar` for buffer-centric small transfers.
- `OpenForRandom` plus the seek functions define the random-access workflow.
- `FIO_GetUnixFileDescriptor` exposes the underlying OS handle for integration with lower-level polling or termios logic, but the contract comments caution that higher layers should still respect the file wrapper.

## Dependencies
- The header depends on `<stdbool.h>` and `GSYSTEM.h`.
- Visibility is controlled through `_FIO_C` / `EXTERN`.
- `extern "C"` support keeps the ABI usable from C++.

## Integration Points
- `GFIO.cc` is the implementation corresponding to this contract.
- `GIO.cc` includes this header and uses it as the bridge between Modula-2-style I/O and raw terminal descriptor manipulation.
- Other runtime code can integrate through `FIO_File` rather than direct Unix fd ownership, while still reaching the raw descriptor when necessary via `FIO_GetUnixFileDescriptor`.

## Risks
- The API surface is broad and stateful. Callers need to distinguish between buffered reads, direct reads, line-state queries, and random-access updates to avoid misuse.
- `FIO_File` is an integer handle, which looks simple but hides internal descriptor-table ownership; using stale handles after `Close` is a realistic risk.
- The public presence of both `GetFileName` and `getFileName` introduces copying versus borrowed-pointer semantics that callers must keep straight.
- `EOF`, `EOLN`, and `WasEOLN` expose subtly different states; incorrect choice can produce off-by-one read logic.

## Test/Build Signals
- The banner says the file is generated from `FIO.def`, so it is part of the generated runtime ABI rather than hand-authored interface design.
- The declaration of standard-stream globals is a signal that module initialization must run before normal use.
- Header-only verification in this subset depends on linking against `GFIO.cc` and the supporting runtime files named by its includes.
