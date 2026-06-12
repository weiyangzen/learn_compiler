# Research: sources/cmake/Source/cmHexFileConverter.h

## Purpose
Declares a small stateless utility for identifying and converting firmware-style text hex files into binary. The header provides a minimal public API intended to be easy to call from build-related code without requiring object lifetime management.

## Important APIs/Data Structures
- `enum FileType { Binary, IntelHex, MotorolaSrec }`:
  - Encodes the supported classifications.
- `static FileType DetermineFileType(std::string const& inFileName)`:
  - Public detection entry point.
- `static bool TryConvert(std::string const& inFileName, std::string const& outFileName)`:
  - Public conversion entry point.

## Control Flow
The class is entirely static, so there is no instance state or lifecycle. Callers are expected to either:
1. Ask for a classification with `DetermineFileType()`, or
2. Call `TryConvert()` directly and treat `false` as either "not a supported text-hex file" or "conversion failed".

This design keeps the header's control flow simple and pushes all parsing logic into the implementation file.

## Dependencies
- Only depends on `<string>` in the public interface.
- The lightweight API shape avoids exposing C stdio or parser details to callers.

## Integration Points
- Easy to consume from commands or generators that need optional hex-to-binary normalization before invoking downstream tools.
- The enum provides a stable way for higher-level code to branch between passthrough and conversion behavior without duplicating format checks.

## Risks
- The boolean return from `TryConvert()` conflates unsupported format, I/O failure, and parse failure; callers needing diagnostics must get them elsewhere or extend the interface.
- The public API does not describe address-model semantics, checksum validation, or partial-output cleanup, so consumers may over-assume what "convert" guarantees.

## Test/Build Signals
- This header's build signal is mainly API stability: successful compilation of callers against the enum and static methods.
- Functional confidence depends on implementation-level tests covering both detection and conversion outcomes.
