# Research: sources/cmake/Source/cmTest.cxx

## Purpose
Implements the configure-time representation of a CTest test entry, including its command, local properties, backtrace, and relevant policy snapshots.

## Important APIs/Data Structures
`cmTest` stores `Name`, `Command`, a `cmPropertyMap`, `CommandExpandLists`, `OldStyle`, owning `cmMakefile*`, creation `cmListFileBacktrace`, and cached policy states for `CMP0158` and `CMP0178`.

## Control Flow
Construction captures the makefile backtrace and the current values of `CMP0158` and `CMP0178`, then marks the test old-style by default. Property reads first check the test-local property map; if not found and the property is chained for `cmProperty::TEST`, lookup falls back to the owning makefile. Command expansion and old-style flags are simple stored toggles.

## Dependencies
Depends on `cmMakefile`, `cmProperty`, `cmState`, `cmPropertyMap`, and `cmValue`.

## Integration Points
`cmTestGenerator` consumes this object to emit `add_test` and `set_tests_properties` script fragments. Configure-time command implementations populate the command vector and properties through these APIs.

## Risks
Property chaining means behavior can depend on directory/global state outside the test object. Policy snapshots are taken at creation time, so callers must create tests under the intended policy context.

## Test/Build Signals
Tests should verify chained property lookup, backtrace capture, old-style versus new-style flags, and retention of `CMP0158`/`CMP0178` for later generation.
