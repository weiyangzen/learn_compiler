# Research: sources/gcc/gcc/m2/gm2-ici/m2linemap.c

## Purpose
Provides a dummy `m2linemap_GetLocationBinary` definition so non-frontend tools can link without the real line-map support.

## Important APIs/Data Structures
- Exported functions: m2linemap_GetLocationBinary
- Direct includes: config.h, system.h

## Control Flow
The file has a single control path: if `m2linemap_GetLocationBinary` is called, it prints a fatal message to `stderr` and exits with status 1. That makes the file a deliberate link-time shim rather than a real implementation.

## Dependencies
Direct textual dependencies come from: config.h, system.h.

## Integration Points
The file is part of the GCC frontend side of GNU Modula-2 and integrates with GCC trees, gimple, diagnostics, option decoding, and garbage-collected GTY metadata. Other frontend passes consume these entry points while constructing trees, gimple, diagnostics, and parser/runtime metadata.

## Risks
Any accidental call in production tooling is fatal by design, so link-time misuse is surfaced only at runtime.

## Test/Build Signals
The key build signal is link success for tools that need the symbol but not real line-map behavior. A useful runtime check is that any accidental execution fails immediately with the hard-coded diagnostic.
