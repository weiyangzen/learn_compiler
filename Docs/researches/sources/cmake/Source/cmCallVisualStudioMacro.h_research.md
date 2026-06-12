# Research: sources/cmake/Source/cmCallVisualStudioMacro.h

## Purpose
Declares the small utility class that exposes Visual Studio macro/command invocation and instance counting to the rest of CMake.

## Important APIs/Data Structures
- `cmCallVisualStudioMacro::CallMacro(std::string const& slnFile, std::string const& macro, std::string const& args, bool logErrorsAsMessages)`.
- `cmCallVisualStudioMacro::GetNumberOfRunningVisualStudioInstances(std::string const& slnFile)`.
- No data members; the class is purely a static API wrapper.

## Control Flow
- The header encodes a stateless design: callers provide the solution file selector, macro name, and arguments directly, and the implementation performs all discovery and execution work.
- `"ALL"` is documented as a special selector for broadcasting to every running Visual Studio instance.

## Dependencies
- Only standard string support in the header.
- Implementation-specific COM and system dependencies are intentionally hidden in the `.cxx`.

## Integration Points
- Intended for modules that need to communicate with a live Visual Studio IDE rather than the compiler or MSBuild alone.
- The static-only shape makes it easy to call from legacy command handlers without object lifetime management.

## Risks
- The header cannot express platform restrictions directly; unsupported-platform semantics are deferred to the implementation.
- Static API design limits extensibility if future callers need richer result information than an integer status/count.

## Test/Build Signals
- Build-time concern is primarily that inclusion remains lightweight.
- Runtime validation belongs to the implementation and should confirm the documented `"ALL"` semantics and error logging behavior.
