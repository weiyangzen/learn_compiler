# Research: sources/cmake/Source/cmProcessTools.cxx

- Purpose: Implements asynchronous process execution and line-oriented output parsing on top of libuv and `cmProcessOutput`.
- Important APIs/data structures: `RunProcess` starts a `cmUVProcessChain`, wraps stdout/stderr in `cmUVStreamRead` callbacks, decodes chunks with separate stream IDs, and returns copied `Status` objects; `LineParser` stores the in-progress line, separator, line end, and logging sink.
- Control flow: `RunProcess` enables builtin output/error streams, starts the chain, attaches read callbacks that feed parsers until they opt out, drives the libuv loop with `UV_RUN_ONCE` until parsers are done and the process finishes, then copies status records; `LineParser::ProcessChunk` accumulates characters until separator or NUL, logs the extracted line, delegates to `ProcessLine`, and clears state.
- Dependencies: Uses `cmUVProcessChain`, `cmUVStream`, `cmProcessOutput`, and libuv.
- Integration points: Supports tool wrappers that need streaming stdout/stderr handling, especially when decoding and line framing must stay consistent across platforms.
- Risks: `RunProcess` reuses one `strdata` buffer for both streams and depends on separate decoder IDs to keep partial multibyte state apart; parser callbacks that retain references to transient chunk buffers would be unsafe.
- Test/build signals: Validation should cover early parser termination, independent stdout/stderr callbacks, line framing on NUL/newline, and accurate status-vector propagation for multi-process chains.
