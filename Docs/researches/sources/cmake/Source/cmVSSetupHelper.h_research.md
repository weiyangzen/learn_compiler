# Research: sources/cmake/Source/cmVSSetupHelper.h

## Purpose
Declares the Windows-specific helper layer used to discover Visual Studio instances and query installation metadata.

## Important APIs/Data Structures
Defines generic COM helpers `SmartCOMPtr` and `SmartBSTR`, the `VSInstanceInfo` data record, and the `cmVSSetupAPIHelper` class with methods for explicit instance selection, installation discovery, version/toolset queries, and SDK-presence checks.

## Control Flow
The header encodes a stateful helper object that caches COM interfaces, remembers requested installation constraints, and stores a chosen instance. Ownership of COM resources is managed through small RAII wrappers rather than ATL or WRL.

## Dependencies
Pulls in the published Visual Studio Setup Configuration header, `<windows.h>`, standard containers/strings, and Windows COM types.

## Integration Points
Consumers on Windows can instantiate `cmVSSetupAPIHelper` with a target major version and then query the chosen installation for generator or toolchain setup.

## Risks
`SmartCOMPtr` is intentionally minimal and does not model full smart-pointer semantics, so misuse outside the patterns in the implementation could leak or double-reference interfaces. The entire interface is Windows-specific and unsuitable for generic inclusion in cross-platform layers without guarding.

## Test/Build Signals
The header's main signal is successful compilation in Windows environments with the Setup Configuration SDK available. It also defines the data contract that the `.cxx` implementation populates.
