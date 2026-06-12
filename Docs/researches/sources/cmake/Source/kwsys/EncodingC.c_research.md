# Research: sources/cmake/Source/kwsys/EncodingC.c

## Purpose
`EncodingC.c` provides the C-level narrow/wide string conversion primitives for KWSys. It wraps standard C library conversions on non-Windows systems and Win32 codepage APIs on Windows, plus convenience duplication helpers that allocate converted buffers.

## Important APIs/Data Structures
- `kwsysEncoding_mbstowcs`: convert multibyte string to wide string.
- `kwsysEncoding_DupToWide`: allocate and return a duplicated wide-string conversion.
- `kwsysEncoding_wcstombs`: convert wide string to multibyte string.
- `kwsysEncoding_DupToNarrow`: allocate and return a duplicated narrow-string conversion.
- `KWSYS_ENCODING_DEFAULT_CODEPAGE`: build-configured codepage used on Windows.

## Control Flow
- Each conversion checks for null input and returns `(size_t)-1` on null.
- On Windows, conversion goes through `MultiByteToWideChar` or `WideCharToMultiByte` with the configured codepage and uses the Win32 convention of subtracting one from the returned count to exclude the terminating null.
- On non-Windows platforms, conversion forwards directly to `mbstowcs` or `wcstombs`.
- Duplication helpers first query required length, allocate with `malloc`, initialize the destination to an empty string, and then perform the real conversion into the allocated buffer.

## Dependencies
- `stdlib.h` for allocation.
- `windows.h` on Windows.
- Generated `Encoding.h` declarations and KWSys configuration headers.

## Integration Points
- Forms the low-level conversion layer used by higher-level C++ encoding helpers in `EncodingCXX.cxx`.
- Useful for plain C consumers inside KWSys or embedded projects that cannot depend on the C++ wrapper layer.
- Critical for Windows path/argv bridging where the OS prefers UTF-16 wide APIs.

## Risks
- Callers own the returned `malloc`-allocated buffers from duplication helpers and must free them correctly.
- Conversion quality depends on the configured default codepage on Windows rather than a guaranteed UTF-8 interpretation.
- Return-length handling mirrors platform APIs closely; edge cases like conversion failure or unrepresentable characters require careful caller interpretation.

## Test/Build Signals
- Direct unit tests should cover round-trips, empty strings, null handling, and non-ASCII characters on Windows.
- Build portability is straightforward but runtime behavior differs materially between Windows and non-Windows implementations.
- Because `EncodingCXX.cxx` depends on these functions, failures often propagate into higher-level command-line and path handling tests.
