# Research: sources/cmake/Source/cmProcessOutput.h

- Purpose: Declares the process-output decoder used to convert external-process byte streams into CMake’s internal text encoding.
- Important APIs/data structures: `Encoding` enum (`None`, `Auto`, `UTF8`, `ANSI`, `OEM`), static `FindEncoding`, Windows-only `defaultCodepage`, constructor with `maxSize`, and three `DecodeText` overloads; Windows builds also carry `codepage`, `bufferSize`, `rawparts`, and private `DoDecodeText`.
- Control flow: Callers choose an encoding, instantiate once, and repeatedly decode stdout/stderr chunks using optional stream IDs so incomplete multibyte characters can be buffered separately.
- Dependencies: Uses `cm::optional`, strings, and vectors; behavior diverges sharply between Windows and non-Windows builds.
- Integration points: Consumed by process-running helpers such as `cmProcessTools` and command-execution utilities that need decoded tool output.
- Risks: Multibyte buffering and codepage selection are subtle on Windows; misuse of `id` or `maxSize` can split characters incorrectly, while non-Windows builds intentionally do no decoding at all.
- Test/build signals: Important tests are encoding-name lookup and Windows-specific decoding of chunked multibyte stdout/stderr with distinct stream IDs.
