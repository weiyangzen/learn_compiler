# Research: sources/cmake/Source/cmVariableWatch.cxx

## Purpose
Implements the storage and dispatch logic behind variable-access watches used to observe reads, writes, and removals of named CMake variables.

## Important APIs/Data Structures
Defines `cmVariableWatch::AddWatch`, `RemoveWatch`, `VariableAccessed`, and `GetAccessAsString`. Watches are stored in `WatchMap`, a `std::map<std::string, VectorOfPairs>`, where each `Pair` holds a callback, caller data, and optional deleter.

## Control Flow
`AddWatch` allocates a shared `Pair`, rejects duplicates for the same method and non-null client data, and appends it to the variable's watcher list. `RemoveWatch` finds the first matching callback and erases it. `VariableAccessed` snapshots the watcher list into `weak_ptr`s before iterating so callbacks may remove themselves or others safely during dispatch.

## Dependencies
Uses only standard containers and smart pointers beyond its own header.

## Integration Points
This file is the generic watch engine used by higher-level commands such as `variable_watch()`. It is designed to be called from makefile/state variable access sites that want instrumentation without owning callback lifetime themselves.

## Risks
Removal only erases the first match, so repeated registrations can leave additional watchers behind. The duplicate check only considers `client_data` when it is non-null, which means null-data registrations of the same method can accumulate. Safe callback mutation is handled carefully, but it still depends on consumers obeying the callback contract.

## Test/Build Signals
The weak-pointer snapshot strategy is an important behavior to preserve in tests involving self-removal or nested watch changes. The file is otherwise platform-neutral and straightforward to compile.
