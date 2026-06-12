# Research: sources/gcc/gcc/m2/mc-boot/GM2Diagnostic.h

## Purpose
`GM2Diagnostic.h` declares the public interface for GNU Modula-2 runtime time and memory diagnostics.

## Important APIs/data structures
- Defines `M2Diagnostic_Diagnostic` as an opaque handle type.
- Defines callback record `M2Diagnostic_DiagProc` for iterating over diagnostics.
- Declares creation APIs for time and memory diagnostics, mutation APIs for timing and memory counters, global heap counters, enable/configuration controls, lookup/accessors, iteration, and report generation.
- `M2Diagnostic_Generate` returns a `DynamicStrings_String`, making dynamic-string ownership part of the public contract.

## Control flow
- The API exposes a typical lifecycle: initialize a diagnostic handle, update it over time, optionally configure enablement defaults, and generate a textual report.
- Separation between per-diagnostic enablement and global default configuration suggests callers may mix static defaults with runtime overrides.

## Dependencies
- Includes `config.h`, `system.h`, `<stdbool.h>`, and `GDynamicStrings.h`.
- Uses `_M2Diagnostic_C` / `EXTERN` for declaration control.

## Integration points
- Allocators, profilers, and instrumented runtime modules include this header to create and update diagnostic handles.
- Consumers that need full report strings rely on the `DynamicStrings_String` return type and therefore also depend on the dynamic-strings subsystem.

## Risks
- Opaque handles and callback records keep the ABI simple but put more burden on callers to respect initialization and lifetime rules.
- The header does not expose whether diagnostics can be disabled at compile time, so callers must tolerate `NULL` or no-op behavior from the implementation.

## Test/build signals
- This header sits at the boundary between instrumentation producers and consumers, so linkage to both diagnostics and dynamic-strings code is a core build requirement.
