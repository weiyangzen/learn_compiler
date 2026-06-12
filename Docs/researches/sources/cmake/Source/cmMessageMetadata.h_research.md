# Research: sources/cmake/Source/cmMessageMetadata.h

## Purpose
Defines a tiny metadata struct used when printing messages through the stdio terminal abstraction.

## Important APIs/data structures
- `struct cmMessageMetadata`
- Fields:
  `title` as optional label text,
  `attrs` as `cm::StdIo::TermAttrSet`, defaulting to `Normal`.

## Control flow
- There is no executable logic in this header; it serves as a passive payload that callers fill before passing to output utilities.

## Dependencies
- Depends on `cmStdIoTerminal.h` for terminal attribute types.

## Integration points
- Used by message-display code such as `cmMessenger` and potentially other system-tool output paths that want colored or titled terminal messages.

## Risks
- Small struct, but terminal rendering behavior can still vary by platform depending on how `attrs` is interpreted.
- The default `title = nullptr` makes absence of a title explicit and depends on downstream null handling.

## Test/build signals
- Build signals are mainly ABI/header consistency.
- Runtime checks should verify that callers can omit `title` and still get sane message formatting, and that terminal attributes are applied only where supported.
