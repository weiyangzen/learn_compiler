# Research: sources/cmake/Source/cmSiteNameCommand.h

## Purpose
Declares the `site_name()` command handler.

## Important APIs/data structures
Exports the free function `cmSiteNameCommand`.

## Control flow
There is no implementation here; it follows the standard `bool(args, status)` command pattern.

## Dependencies
Uses standard string/vector headers and a forward declaration of `cmExecutionStatus`.

## Integration points
Serves as the declaration side of the host-name cache command implemented in `cmSiteNameCommand.cxx`.

## Risks
No interface-specific complexity is visible here; behavior risk is concentrated in the platform-sensitive implementation.

## Test/build signals
No local test/build cues beyond the normal command declaration shape.
