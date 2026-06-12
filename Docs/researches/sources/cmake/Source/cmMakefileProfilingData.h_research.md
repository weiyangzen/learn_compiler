# Research: sources/cmake/Source/cmMakefileProfilingData.h

## Purpose
Declares a small profiling sink that records named begin/end events to a JSON stream, plus an RAII wrapper for scoped profiling.

## Important APIs/data structures
- `cmMakefileProfilingData(std::string const&)` opens a profiling destination.
- `StartEntry(category, name, args)` and `StopEntry()` form the explicit event API.
- Nested `RAII` type disables copy, supports move, and stores a raw `cmMakefileProfilingData*` for deferred stop.
- Data members are the output stream and a JSON stream writer.

## Control flow
- The declared API supports two usage styles:
  manual begin/end with `StartEntry` and `StopEntry`,
  or scoped begin/end through the nested `RAII` object.
- Move-only semantics on `RAII` show that ownership of the pending stop action is transferable but singular.

## Dependencies
- Depends on `cm::optional<Json::Value>` for optional arguments and `cmsys::ofstream` for file output.
- Forward-declares `Json::StreamWriter` to keep the header lighter.

## Integration points
- Consumers can store a `cmMakefileProfilingData` instance for a build phase and create temporary `RAII` guards around sub-operations.
- The signature shape suggests integration with trace viewers expecting structured event arguments.

## Risks
- Raw-pointer ownership inside `RAII` requires the parent `cmMakefileProfilingData` to outlive any active guard.
- Because the destructor is `noexcept`, implementation must convert failures to diagnostics instead of exceptions.

## Test/build signals
- Build signals include correct move-only behavior and clean forward declaration usage.
- Runtime tests should verify explicit and RAII-based balanced event recording and safe destruction ordering.
