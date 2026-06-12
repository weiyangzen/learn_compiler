# Research: sources/cmake/Source/cmProcessOutput.cxx

- Purpose: Implements encoding detection and chunk-aware text decoding for process output, with full behavior only on Windows.
- Important APIs/data structures: `FindEncoding` maps strings to enum values; the constructor chooses a code page; `DecodeText` either swaps raw text through unchanged on non-Windows or performs buffered multibyte decoding with `rawparts`; `DoDecodeText` wraps `MultiByteToWideChar` and `WideCharToMultiByte`.
- Control flow: On Windows, each decode optionally prepends a per-stream buffered tail, detects incomplete multibyte sequences when the incoming chunk exactly matches the configured pipe buffer size, temporarily strips an incomplete trailing byte sequence, decodes the rest, and preserves leftovers for the next call.
- Dependencies: Uses Win32 codepage APIs (`GetConsoleCP`, `GetOEMCP`, `GetACP`, `GetCPInfoExW`, `CharPrevExA`, `IsDBCSLeadByteEx`, `MultiByteToWideChar`, `WideCharToMultiByte`) and `cm::make_unique`.
- Integration points: Underpins streaming process readers that need textual rather than raw byte output.
- Risks: The incomplete-character heuristic only runs when chunk length equals `bufferSize`, so mismatched pipe sizes can bypass it; ANSI/OEM/Auto selection depends on host console state and can produce surprising results.
- Test/build signals: Windows-focused tests should cover DBCS lead-byte boundaries, UTF-8 chunk tails, separate stdout/stderr buffering, and graceful fallback when conversion fails.
