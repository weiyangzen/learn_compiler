# Research: sources/cmake/Source/cmListFileCache.h

## Purpose

This header defines the data model for parsed CMake listfiles and for backtrace-tagged values derived from them. It provides argument, function, source-context, and backtrace abstractions that allow parsers and later execution/diagnostic stages to preserve origin information.

## Important APIs and Data Structures

- `struct cmListFileArgument`
  - Stores one parsed argument’s textual value, delimiter kind (`Unquoted`, `Quoted`, `Bracket`), and source line.
  - Equality compares value and delimiter, not line.
- `class cmListFileFunction`
  - Immutable shared-value wrapper around one parsed command invocation.
  - Exposes `OriginalName`, lowercased command name, starting/ending line, and argument vector.
  - Internally stores data in a `shared_ptr<Implementation const>`, making copies cheap and semantically shared.
- `class cmListFileContext`
  - Carries file path, line, optional command name, and optional deferred-execution id.
  - Provides helpers `FromListFilePath` and `FromListFileFunction` to build context records from file-level or command-level positions.
  - Uses `DeferPlaceholderLine = -1` to encode deferred contexts.
- `class cmListFileBacktrace`
  - Strong typedef over `cmConstStack<cmListFileContext, cmListFileBacktrace>`, representing a persistent call stack with value semantics.
- `template <typename T> class BT`
  - Wraps a single value and one backtrace; equality and ordering intentionally ignore the backtrace.
- `template <typename T> class BTs`
  - Similar to `BT`, but stores multiple backtraces for one logical value.
- Helper functions in namespace `cm`:
  - `remove_BT` overloads strip backtrace wrappers from one value, a `std::vector<BT<T>>`, or a `std::set<BT<T>>`.
- `cmExpandListWithBacktrace(...)` expands a serialized CMake list into `std::vector<BT<std::string>>`.
- `struct cmListFile`
  - Owns `std::vector<cmListFileFunction> Functions`.
  - Declares `ParseFile` and `ParseString`.

## Control Flow

1. Parser code constructs `cmListFileArgument` and `cmListFileFunction` instances as it recognizes commands.
2. `cmListFileFunction` lowers the original command name during construction and stores all parsed metadata in an immutable implementation object.
3. Diagnostic and execution code build `cmListFileContext` values from either whole-file or individual-function positions and push them into `cmListFileBacktrace`.
4. `BT` and `BTs` wrappers let later stages carry origin information without changing ordering/equality semantics of the underlying logical values.
5. `cmListFile` serves as the mutable parse-result container that parser implementations populate through `ParseFile`/`ParseString`.

## Dependencies

- Includes `cmConstStack.h` for the persistent backtrace stack implementation.
- Includes `cmList.h` because `cmExpandListWithBacktrace` and some related types depend on `cmList`.
- Includes `cmSystemTools.h` because `cmListFileFunction::Implementation` lowercases names through `cmSystemTools::LowerCase`.
- Uses `cm::optional` and `cm::string_view` from CMake utility headers.

## Integration Points

- `cmListFileCache.cxx` implements parsing and the stream/comparison/helper functions declared here.
- The `BT<std::string>` type is referenced by `cmList.h`, creating a two-way integration between list expansion and backtrace-aware argument transport.
- Any CMake subsystem that needs rich diagnostics can attach or inspect `cmListFileBacktrace` and `cmListFileContext` objects defined here.
- `cmListFileFunction::LowerCaseName()` gives parser consumers a normalized command identifier while still preserving the original spelling for messages.

## Risks

- Equality/ordering for `BT` and `BTs` ignore backtraces by design. This is efficient for set/vector operations but can collapse distinct origins into one logical value, which is important to remember when aggregating diagnostics.
- `cmListFileFunction` hides mutability behind shared immutable state. This makes copying cheap, but users expecting deep independent copies may not realize state is intentionally shared.
- `cmListFileContext` move assignment is conditionally deleted before C++17 due to noexcept concerns; portability-sensitive code must respect that ABI distinction.

## Test and Build Signals

- The header’s comparison and stream operators for `cmListFileContext` imply direct unit-testable formatting and ordering behavior.
- Shared-value semantics in `cmListFileFunction` and backtrace wrappers are compile-time integration points; template and copy/move correctness are key build signals.
- `extern template` for `cmConstStack` signals that one implementation file must provide the instantiation, and link errors would expose mismatches quickly.
