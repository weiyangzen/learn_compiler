# Research: sources/autoconf/lib/Autom4te/Request.pm

## Purpose
`Autom4te::Request` models one autom4te macro-trace request: which include paths, input files, and traced macros define a cacheable m4 run.

## Important APIs/Data Structures
The core data structure is a `Class::Struct` object with fields `id`, `valid`, `path`, `input`, and `macro`. The module adds two behavioral methods: `marshall($self)` to serialize an object with `Data::Dumper`, and `includes_p($self, @macro)` to test whether the request already covers a set of traced macros.

## Control Flow
There is no long control path. Construction is handled by `Class::Struct`; `marshall` creates a `Data::Dumper` instance, enables indentation, attempts sorted keys when the runtime supports it, and returns Perl source text. `includes_p` is a simple membership check over the request's macro hash.

## Dependencies
It depends on `Carp`, `Class::Struct`, and `Data::Dumper`. The serialization format is therefore Perl code, not a neutral interchange format.

## Integration Points
`Autom4te::C4che` creates, mutates, serializes, and reloads these objects to represent cached trace work. The `id` field is used as a cache-file key, while `valid` tracks whether additional macro traces have invalidated the request.

## Risks
Because serialization is executable Perl text, any consumer that reloads a dump is trusting the cache file as code. The object does not enforce invariants around `path`, `input`, or `macro`, so callers must maintain consistency when mutating accessor-backed structures.

## Test/Build Signals
Stable request dumps and correct `includes_p` results are the main signals. In practice, autom4te cache reuse depends on these objects comparing macro coverage and round-tripping cleanly through `Data::Dumper`.
