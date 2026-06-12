# Research: sources/gcc/libcody/buffer.cc

## Purpose
This file implements `Cody::Detail::MessageBuffer`, the wire-format buffer used by libcody clients and servers. It is responsible for assembling outgoing request/response lines, quoting and escaping words, reading raw bytes from file descriptors, and lexing complete message blocks back into tokens.

## Important APIs/Data Structures
- `MessageBuffer::BeginLine`, `Append`, `AppendWord`, `AppendInteger`.
- I/O primitives: `Write(int fd) noexcept`, `Read(int fd) noexcept`.
- Parser helpers: `Lex(std::vector<std::string> &)`, `LexedLine(std::string &)`.
- Internal state:
  - `buffer`
  - `lastBol`
  - continuation marker `CONTINUE`

## Control Flow
1. Writers start lines with `BeginLine`, append words or integers, then later call `PrepareToWrite` from the header side.
2. `Append` optionally quotes/escapes characters outside the protocol’s safe word alphabet.
3. `Write` pushes the buffered message block to a file descriptor and tracks partial progress via `lastBol`.
4. `Read` grows the buffer, reads available bytes, and scans for newline-terminated records with optional continuation lines.
5. `Lex` tokenizes the next buffered line, handling quoted strings and backslash escapes, and reports malformed input as `EINVAL`.

## Dependencies
- Includes `internal.hh` for assertions and shared declarations.
- Uses standard library algorithms/strings plus POSIX `read`/`write`.
- Declared public surface comes from `cody.hh`.

## Integration Points
- Used by both `Client` and `Server` in libcody for all request and response traffic.
- Its lexical rules define the practical wire protocol for module-repository and include-translation messages.
- `DirectProcess` and file-descriptor transport paths both rely on this class.

## Risks
- Protocol framing is line-based and stateful; malformed quoting or unexpected extra data terminates parsing with fairly coarse errors.
- `Read` and `Write` expose `errno`-style semantics directly, so callers must handle `EAGAIN`/`EINTR` correctly.
- The quoting grammar is bespoke; interoperability depends on every producer following exactly the same escaping rules.

## Test/Build Signals
- Strong runtime signal: every libcody request/response path passes through this implementation.
- Good unit-test surfaces include quoting, escape decoding, continuation handling, partial writes, and malformed input detection.
- Build signal: compile requires POSIX I/O availability and the internal support header.
