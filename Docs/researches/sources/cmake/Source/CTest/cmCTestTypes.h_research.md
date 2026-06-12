# Research: sources/cmake/Source/CTest/cmCTestTypes.h

## Purpose
Declares small shared types for CTest behavior control. In this file, the main concern is how test output truncation is represented and parsed.

## Important APIs/Data Structures
- `cmCTestTypes::TruncationMode` defines the three supported policies: `Tail`, `Middle`, and `Head`.
- `SetTruncationMode` is the string-to-enum conversion hook used by configuration-reading code.

## Control Flow
- Configuration readers take a string value from cache/custom files, call `SetTruncationMode`, and then store the enum in handler options.
- The enum is later consumed by output-formatting code, not by this header itself.

## Dependencies
- Depends only on `cm::string_view` and the generic configuration include wrapper.

## Integration Points
- Included by the test handler and any code that needs a stable type for output truncation policy.

## Risks
- Because this is shared configuration vocabulary, even small changes ripple into user-visible option handling and log messages.

## Test/Build Signals
- Build/test signal comes from downstream handler behavior when users configure truncation policy through CTest custom settings.
