# Research: sources/cmake/Utilities/cmcurl/lib/fileinfo.c

## Purpose
Implements the minimal allocation and cleanup helpers for `struct fileinfo`, the internal wrapper used by FTP directory-list parsing and wildcard matching. The file exists to centralize lifecycle handling for parsed file metadata and its backing dynamic buffer.

## Important APIs/Data Structures
- `struct fileinfo`: declared in `fileinfo.h`; wraps public `struct curl_fileinfo`, a linked-list node, and a `dynbuf` used to store parsed LIST line text.
- `Curl_fileinfo_alloc()`: returns a zero-initialized `struct fileinfo`.
- `Curl_fileinfo_cleanup(struct fileinfo *finfo)`: frees the embedded dynamic buffer and the wrapper object.

## Control Flow
- `Curl_fileinfo_alloc()` is a thin `curlx_calloc` wrapper with no post-allocation initialization beyond zero-fill.
- `Curl_fileinfo_cleanup()` is null-safe, then frees `finfo->buf` with `curlx_dyn_free()` before releasing the wrapper with `curlx_free()`.
- The implementation is compiled only when FTP support is enabled.

## Dependencies
- `fileinfo.h` for the wrapper declaration.
- `curlx_calloc`, `curlx_free`, and `curlx_dyn_free` from curl’s support layer.
- `CURL_DISABLE_FTP` build flag gates the whole unit.

## Integration Points
- `ftplistparser.c` allocates one `fileinfo` per in-progress parsed LIST entry and hands completed ones into wildcard file lists.
- Wildcard cleanup paths call `Curl_fileinfo_cleanup()` via list destructors and parser error handling.

## Risks
- The file assumes callers initialize and use `finfo->buf` correctly after allocation; this translation unit does not enforce that contract.
- Because the wrapper owns buffer storage used for in-place string offsets, callers must not retain pointers into `finfo->buf` after cleanup.

## Test/Build Signals
- Build-time signal is straightforward: the file disappears under `CURL_DISABLE_FTP`.
- No unit annotations appear here; confidence depends on higher-level FTP LIST and wildcard tests that exercise allocation, parse success, and cleanup on errors.
