# Research: sources/cmake/Source/cmFastbuildLinkLineComputer.cxx

## Purpose
Implements the Fastbuild-specific link-line adapter that rewrites library references into Fastbuild path syntax.

## Important APIs/Data Structures
- Constructor forwards the output converter and state directory to `cmLinkLineComputer` and stores a `cmGlobalFastbuildGenerator` pointer.
- `ConvertToLinkReference` overrides the base hook and delegates to `GG->ConvertToFastbuildPath`.

## Control Flow
The implementation is minimal: the object is constructed with the surrounding generator context, then each link reference conversion is handled by the global Fastbuild generator rather than by local path logic in this class.

## Dependencies
- `cmGlobalFastbuildGenerator`.
- Base class `cmLinkLineComputer` and the forward-declared `cmOutputConverter`.

## Integration Points
This file is part of the Fastbuild generator backend. It plugs into the generic link-line computation framework but defers path syntax decisions to the Fastbuild global generator.

## Risks
- The class is only as correct as `cmGlobalFastbuildGenerator::ConvertToFastbuildPath`; it adds no validation.
- Stored pointer `GG` must outlive the link-line computer instance.

## Test/Build Signals
Fastbuild backend tests should verify that converted link references match expected Fastbuild path syntax across static/shared library inputs and path edge cases.
