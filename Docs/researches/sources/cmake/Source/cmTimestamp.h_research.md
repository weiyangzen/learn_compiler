# Research: sources/cmake/Source/cmTimestamp.h

## Purpose
Declares the timestamp utility class used to format current and file-based times into strings.

## Important APIs/Data Structures
Public methods are `CurrentTime`, `FileModificationTime`, and two `CreateTimestampFromTimeT` overloads. Private helpers are `CreateUtcTimeTFromTm` and `AddTimestampComponent`.

## Control Flow
The header indicates a layered design: gather or receive a `time_t`, then pass it through a formatter that understands custom timestamp components.

## Dependencies
Depends on `<ctime>`, `<cstdint>`, `std::string`, and `cm::string_view`.

## Integration Points
Consumed by higher-level CMake command implementations that need formatted timestamps.

## Risks
The public API exposes both formatting and file-stat behavior, so callers may assume consistent cross-platform output that the implementation has to work hard to preserve.

## Test/Build Signals
Compile-time inclusion is straightforward; runtime tests should exercise both overloads and custom format-string behavior.
