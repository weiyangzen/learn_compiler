# Research: sources/autoconf/lib/Autom4te/C4che.pm

## Purpose
`Autom4te::C4che` manages the autom4te cache of m4 tracing requests so repeated runs can reuse prior macro-trace work keyed by include path and input set.

## Important APIs/Data Structures
The central state is the package-global `@request`, which stores `Autom4te::Request` objects. Main APIs are `retrieve`, `register`, `request`, `marshall`, `save`, `good_version`, and `load`. Requests are identified by their `path` and `input` arrays, while `macro` and `valid` are updated as the cache coverage changes.

## Control Flow
`request` is the high-level entry point: it tries `retrieve`, falls back to `register`, then merges newly requested macros into the existing request and marks it invalid if coverage expanded. `save` rewinds and truncates a provided file object before writing a version header plus the serialized request list. `good_version` checks the first line against the expected generator version, and `load` slurps the rest of the file and `eval`s it to restore `@request`.

## Dependencies
It depends on `Carp`, `Data::Dumper`, and `Autom4te::Request`. Its file methods assume the caller passes an object supporting `seek`, `truncate`, `getline`, `getlines`, and `name`, typically `Autom4te::XFile`.

## Integration Points
This module is part of the autom4te execution/cache layer. Other code can ask for a request matching a path/input tuple, decide whether cached traces are still valid, and persist the request graph to a versioned cache file.

## Risks
The cache load path executes file contents with `eval`, so cache corruption or hostile modification becomes code execution. Freshness is only tracked at the macro-request level; the comments explicitly note that dependency invalidation against included files is outside this module's scope. Because all state is global, concurrent or reentrant use would need external coordination.

## Test/Build Signals
The version header written by `save` and verified by `good_version` is the main build signal. Effective cache reuse depends on `retrieve` finding matching path/input tuples and `request` flipping `valid` when macro coverage expands.
