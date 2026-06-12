# Research: sources/gcc/gcc/m2/pge-boot/GFIO.cc

## Purpose
`GFIO.cc` implements the generated GNU Modula-2 buffered file I/O runtime. It wraps OS file descriptors in a Modula-2-facing `FIO_File` index, provides buffered and direct read/write paths, tracks logical file state such as EOF/EOLN, exposes random-access repositioning, and initializes standard streams plus an error sentinel.

## Important APIs/Data Structures
- Public lifecycle and capability APIs are `FIO_IsNoError`, `FIO_IsActive`, `FIO_Exists`, `FIO_OpenToRead`, `FIO_OpenToWrite`, `FIO_OpenForRandom`, `FIO_Close`, plus lower-level variants `FIO_exists`, `FIO_openToRead`, `FIO_openToWrite`, and `FIO_openForRandom`.
- Public data movement APIs are `FIO_ReadNBytes`, `FIO_ReadAny`, `FIO_WriteNBytes`, `FIO_WriteAny`, `FIO_ReadChar`, `FIO_UnReadChar`, `FIO_ReadString`, `FIO_WriteChar`, `FIO_WriteLine`, `FIO_WriteString`, `FIO_ReadCardinal`, and `FIO_WriteCardinal`.
- Public state/query APIs are `FIO_EOF`, `FIO_EOLN`, `FIO_WasEOLN`, `FIO_GetUnixFileDescriptor`, `FIO_SetPositionFromBeginning`, `FIO_SetPositionFromEnd`, `FIO_FindPosition`, `FIO_GetFileName`, `FIO_getFileName`, `FIO_getFileNameLength`, and `FIO_FlushOutErr`.
- Core private structures:
  - `FIO_NameInfo` stores filename pointer and size.
  - `FIO_buf` stores buffer validity, absolute start offset, current position, backing storage, filled size, total size, and unread/unused count.
  - `FIO_fds` stores OS fd, name info, file status, access mode, output flag, buffer pointer, and absolute position.
- Global state is `FileInfo`, an `Indexing_Index` mapping `FIO_File` integers to `FIO_fds *`, and `Error`, the reserved error descriptor id. Standard handles `FIO_StdIn`, `FIO_StdOut`, and `FIO_StdErr` are initialized through the public header.
- Key enums:
  - `FIO_FileStatus`: `successful`, `outofmemory`, `toomanyfilesopen`, `failed`, `connectionfailure`, `endofline`, `endoffile`.
  - `FIO_FileUsage`: `unused`, `openedforread`, `openedforwrite`, `openedforrandom`.

## Control Flow
- `_M2_FIO_init` calls `Init`, which allocates the descriptor index, reserves descriptor `0` as `Error`, preinitializes standard handles `1`, `2`, and `3`, and registers `FIO_FlushOutErr` as a termination hook through `M2RTS_InstallTerminationProcedure`.
- Opening a file follows `GetNextFreeDescriptor` -> `InitializeFile` -> `ConnectToUnix`. `InitializeFile` allocates the descriptor record, copies the filename, allocates an optional buffer, sets usage/output metadata, and stores the pointer into `FileInfo`.
- `PreInitialize` is a special path used only by `Init` to bind already-open OS descriptors for stdio and the error pseudo-handle.
- Read paths split by size:
  - `BufferedRead` always refills through the internal buffer first and is used by `FIO_ReadAny` and `FIO_ReadChar`.
  - `ReadFromBuffer` first consumes any buffered bytes, then performs direct `libc_read` calls and invalidates the buffer for large reads; `FIO_ReadNBytes` uses this path.
- Write paths split similarly:
  - `BufferedWrite` copies into the buffer and flushes when full; `FIO_WriteAny` and `FIO_WriteChar` use it.
  - `FIO_WriteNBytes` flushes first and then writes directly with `libc_write`.
- `CheckAccess` is a central guard for mode mismatches and null descriptors. It emits diagnostics to `StdErr` and halts on invalid use.
- Logical line state is updated by `SetEndOfLine`, which maps the most recently read character to `FIO_endofline` or `FIO_successful`. `FIO_EOLN` peeks by reading one char and then `UnReadChar`-ing it.
- Random access APIs flush buffers, clear buffer bookkeeping, perform `lseek`, and resynchronize `abspos`/`bufstart`.
- `_M2_FIO_fini` flushes stdout and stderr.

## Dependencies
- Direct includes are `GFIO.h`, `GSYSTEM.h`, `GASCII.h`, `GStrLib.h`, `GStorage.h`, `GNumberIO.h`, `GIndexing.h`, `GM2RTS.h`, `Glibc.h`, and `Gwrapc.h`.
- The descriptor table depends heavily on `GIndexing.cc` for allocation and slot lookup.
- Buffer memory and descriptor allocation depend on `Storage_ALLOCATE`.
- OS integration is abstracted through `libc_open`, `libc_creat`, `libc_read`, `libc_write`, `libc_lseek`, and `wrapc_*` flag wrappers.
- Formatting of diagnostics depends on `StrLib` and `NumberIO`, with helper routines `StringFormat1`, `FormatError1`, and `FormatError2`.

## Integration Points
- `GFIO.h` is the public contract for this implementation.
- `GIO.cc` depends on `GFIO.h` and uses `FIO_StdIn`, `FIO_StdOut`, `FIO_StdErr`, `FIO_ReadChar`, `FIO_WriteChar`, `FIO_FlushBuffer`, and `FIO_GetUnixFileDescriptor` to implement terminal-oriented I/O.
- The implementation relies on `GIndexing.cc` to manage the sparse descriptor table instead of hand-rolling its own array growth logic.
- Runtime startup/shutdown integration occurs through `_M2_FIO_init`, `_M2_FIO_fini`, and the installed termination procedure.

## Risks
- `CheckAccess` halts the process on several API misuse paths instead of returning an error, so callers must treat access mode and descriptor lifetime carefully.
- `FIO_UnReadChar` supports only a narrow pushback model and has complex buffer-state rewriting; repeated or unexpected use can trigger diagnostics or state corruption.
- Random-access repositioning always forces `lseek` because the condition is `if ((fd->abspos != pos) || true)`, which disables a potential fast path and signals prior correctness concerns around `abspos`.
- Error reporting is stateful and coarse. Many functions signal failure only by updating `fd->state` and returning zero or `ASCII_nul`, which can mask the root cause if callers do not check state immediately.
- `FIO_getFileNameLength` returns `name.size`, which includes the guaranteed trailing nul byte, so external consumers must not assume it is the printable character count.
- Descriptor `0` is a special error object, not a real OS handle. Code that assumes `FIO_File` values map directly to Unix fds would be wrong.

## Test/Build Signals
- The file is generated from `FIO.mod`, so local edits are regeneration-sensitive.
- `_M2_FIO_init` / `_M2_FIO_fini` and `M2RTS_InstallTerminationProcedure` are strong signals that build correctness depends on the GNU Modula-2 runtime module loader and shutdown path.
- Standard stream preinitialization and the explicit error pseudo-descriptor make this file central to bootstrapping higher-level I/O in the `pge-boot` runtime subset.
