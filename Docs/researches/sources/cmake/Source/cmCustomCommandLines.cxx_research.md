# Research: sources/cmake/Source/cmCustomCommandLines.cxx

## Purpose
Implements tiny helpers for constructing custom-command line containers. It reduces boilerplate when code needs to create one command line or a one-command list.

## Important APIs/Data Structures
`cmMakeCommandLine` converts an initializer list of `cm::string_view` into a `cmCustomCommandLine`. `cmMakeSingleCommandLine` wraps that result in a `cmCustomCommandLines` list.

## Control Flow
Both functions reserve storage, copy string views into owned `std::string` entries, and return container objects by value. There is no validation or escaping logic here.

## Dependencies
Only depends on the container declarations from `cmCustomCommandLines.h`. All interesting semantics live in users of these helpers.

## Integration Points
These helpers are convenient for generator code or tests that need to synthesize custom-command payloads programmatically. They complement the broader `cmCustomCommand` abstraction without depending on generator state.

## Risks
The functions are intentionally minimal, so callers may over-assume that they normalize or escape inputs; they do not. Any future extension to command-line metadata would require revisiting these plain vector constructors.

## Test/Build Signals
Behavior is deterministic and easy to validate through simple unit-style checks on container shapes. Build impact is low because the file contains no platform or policy logic.
