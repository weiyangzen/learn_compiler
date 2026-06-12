# Research: sources/cmake/Source/cmStdIoTerminal.h
## Purpose
Declares the terminal-color abstraction used for colored text output in CMake's stdio layer.

## Important APIs/Data Structures
`TermAttr` enumerates foreground and background style/color choices, `kTermAttrCount` defines the enum-set width, `TermAttrSet` is the attribute container, and `Print(OStream&, TermAttrSet const&, cm::string_view)` is the public output function.

## Control Flow
The header presents a simple data-plus-function interface: callers choose an output stream and a set of attributes, and the implementation decides how to apply them for the current terminal kind.

## Dependencies
Depends on fixed-width integers, `cm::string_view`, `cmext::enum_set`, and the forward declaration of `OStream`.

## Integration Points
Used by code that wants portable colored output without dealing directly with VT100 escape codes or Windows console APIs.

## Risks
The attribute vocabulary is intentionally small and platform-abstract, so not every terminal capability maps perfectly. Behavior is also tied to the terminal-kind detection implemented elsewhere.

## Test/Build Signals
Compile-time signals are mostly enum and enum-set consistency. Runtime tests need to verify actual emitted formatting on both VT100 and Windows-console paths.
