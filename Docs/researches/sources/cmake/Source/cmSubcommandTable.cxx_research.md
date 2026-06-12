# Research: sources/cmake/Source/cmSubcommandTable.cxx

## Purpose
`cmSubcommandTable.cxx` implements a small reusable dispatcher for commands that expose many named subcommands. It turns an initializer list of name/function pairs into a sorted lookup table and provides a uniform error path for unknown subcommands.

## Important APIs/Data Structures
- `cmSubcommandTable::cmSubcommandTable(std::initializer_list<InitElem>)`: copies initializer entries into internal storage and sorts them by key.
- `bool cmSubcommandTable::operator()(cm::string_view key, std::vector<std::string> const& args, cmExecutionStatus& status) const`: performs lookup and invokes the matching function pointer.
- `Impl`: `std::vector<Elem>` storing `(subcommand-name, function-pointer)` pairs.

## Control Flow
- Construction:
  - copy initializer entries into `Impl`,
  - sort the vector lexicographically by subcommand name.
- Invocation:
  - `std::lower_bound` searches the sorted vector for `key`,
  - if found, call the stored handler with the original argument vector and execution status,
  - otherwise set `status` to `"does not recognize sub-command <key>"` and return `false`.

## Dependencies
- `cmExecutionStatus` for error reporting.
- `cmStringAlgorithms.h` for `cmStrCat`.
- Standard `<algorithm>` for `sort` and `lower_bound`.

## Integration Points
- Used by command implementations such as `cmStringCommand` to avoid hand-written `if/else` chains for subcommand dispatch.
- Because handlers receive the full `args` vector unchanged, this utility delegates all subcommand-specific validation and side effects to the caller-provided functions.
- The sorted-vector design favors static tables with few allocations and predictable lookup behavior.

## Risks
- Lookup is case-sensitive and exact; a typo in the initializer list silently changes public command behavior.
- `cm::string_view` keys rely on the referenced string storage remaining valid. Static string literals are safe, but non-static data would be dangerous.
- Error messaging is generic, so callers needing richer diagnostics must handle validation after successful dispatch rather than here.

## Test/Build Signals
- The implementation is deterministic and simple enough for direct unit testing around ordering and unknown-command errors.
- Sorting at construction means runtime behavior depends on comparator consistency; any mismatch between sort and lookup comparator would be a high-impact regression.
- No platform or feature guards appear here, indicating this utility should compile uniformly across all CMake build configurations.
