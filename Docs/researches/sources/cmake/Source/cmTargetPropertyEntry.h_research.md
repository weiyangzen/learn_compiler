# Research: sources/cmake/Source/cmTargetPropertyEntry.h

## Purpose
Declares the polymorphic wrapper for one target property entry after parsing but before generator-context evaluation.

## Important APIs/Data Structures
Key API includes `Create`, `Evaluate`, `GetBacktrace`, `GetInput`, `GetHadContextSensitiveCondition`, and the exposed `LinkItem` reference. The static `NoLinkItem` supports entries not associated with a particular link item.

## Control Flow
The header defines an abstract interface: factory creation decides whether an entry is static text or a compiled generator expression, and later generator code evaluates it in context.

## Dependencies
Depends on `cmListFileCache` for backtraces and forward declarations for generator targets, link items, generator-expression context, and the DAG checker.

## Integration Points
Used by link/property evaluation code that needs a uniform way to carry source text, backtrace, and optional link-item association through later expansion stages.

## Risks
This interface sits between parsing and generator evaluation; mismatches here can erase provenance or mis-handle context-sensitive expressions.

## Test/Build Signals
Compile-time compatibility with generator-expression and link-item code is the main signal. Runtime tests should verify derived implementations preserve backtraces and expose the original input string.
