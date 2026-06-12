# Research: sources/cmake/Source/CPack/WiX/cmWIXSourceWriter.cxx

## Purpose
Implements the low-level XML writer used by all WiX source/include emitters.

## Important APIs/Data Structures
- Element lifecycle methods: `BeginElement`, `EndElement`, `AddTextNode`, `AddAttribute`, `AddProcessingInstruction`.
- WiX-version helper methods: `BeginElement_StandardDirectory()` and `EndElement_StandardDirectory()`.
- GUID helpers: `CreateGuidFromComponentId()` and `CreateCmakeGeneratedGuidFromComponentId()`.
- Internal `Elements` stack and `State` enum track open-tag state and nesting.

## Control Flow
Construction writes the XML declaration and root `Wix` or `Include` element with the correct namespace. Calls then stream XML incrementally while maintaining whether the current tag is still open. Destruction verifies only the root remains open and closes it, reporting malformed writer usage through the CPack logger.

## Dependencies
Uses `cmCryptoHash` and `cmUuid` for deterministic GUID generation, `cmCPackLog` for misuse reporting, and `windows.h` for platform compatibility in WiX-oriented builds.

## Integration Points
This class is the base for directory, file, and feature writers, and is also used directly for `.wxi` include files. GUID behavior is controlled by the generator’s selected `GuidType`.

## Risks
This is a stateful streaming writer with limited safety nets; mismatched begin/end calls only surface as runtime log errors. The destructor-based finalization pattern means misuse can be detected late. GUID generation policy directly affects MSI upgrade/component identity behavior.

## Test/Build Signals
Strong build signal because most WiX emitters inherit from it. Useful tests would exercise namespace selection, escaping, deterministic GUID generation, and malformed nesting detection.
