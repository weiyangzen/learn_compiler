# Research: sources/cmake/Source/cmIDEOptions.h

## Purpose
Declares the reusable base class for translating compiler command-line options into IDE-oriented settings, definitions, and include directories.

## Important APIs/Data Structures
- Public mutation/query surface: `AddDefine`, `AddInclude`, `AddFlag`, `AppendFlag`, `RemoveFlag`, `HasFlag`, and `GetFlag`.
- `FlagValue` extends `std::vector<std::string>` with assignment and append helpers tailored to IDE flag serialization.
- Protected state includes `FlagMap`, `Defines`, `Includes`, parser-state booleans, `DoingFollowing`, and the fixed `FlagTable` array.
- `StoreUnknownFlag` is pure virtual and forces subclasses to decide how unknown options are preserved.

## Control Flow
The header defines the parser’s stateful design: callers feed tokens into `HandleFlag`, which consults the installed flag tables, mutates the tracked collections, and delegates unrecognized tokens to subclasses.

## Dependencies
Uses standard containers and forward-declares `cmIDEFlagTable` to keep consumers decoupled from the flag-table definition.

## Integration Points
This class is a superclass contract for IDE backends that need a normalized option model. The protected `FlagTable` and virtual unknown-flag sink are the primary extension seams.

## Risks
The class exposes low-level mutable operations, so derived classes can construct inconsistent state if they mix direct `Add*` calls with `HandleFlag` parsing carelessly. The fixed `FlagTableCount` also makes table registration capacity explicit.

## Test/Build Signals
Build signal is mostly ABI/API stability: changing member layout or the pure virtual hook affects all derived IDE option handlers. Functional validation must come from subclasses exercising the parser.
