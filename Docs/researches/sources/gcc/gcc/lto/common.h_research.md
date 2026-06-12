# Research: sources/gcc/gcc/lto/common.h

## Purpose
`common.h` is the shared header for the plugin/lto1 string tables described above. In this subset it exists to provide the common resolution-name table definition used by lightweight consumers that need LTO resolution labels without pulling in the whole compiler-side implementation.

## Important APIs/data structures
- `static const char *lto_resolution_str[10]` is the only concrete definition in this header. It maps numeric resolution states to strings such as `UNKNOWN`, `PREVAILING_DEF`, and `RESOLVED_DYN`.
- The table is `static`, so every translation unit including the header gets its own local copy.

## Control flow
There is no runtime control flow. Inclusion of the header injects the static lookup table into the including translation unit at compile time.

## Dependencies
- The file is self-contained in the subset shown here and does not include other headers.
- The semantic dependency is on the plugin/LTO resolution enum ordering remaining consistent with the table indices.

## Integration points
- Small tools or shared code that only need to stringify resolution states can include this header directly.
- Because `common.cc` also defines a non-static `lto_resolution_str`, this header is likely serving a different build slice where a private per-TU copy is preferable to linking the shared object definition.

## Risks
- Dual definitions are an obvious maintenance hazard: if the header’s `static` table and the compiled table in `common.cc` diverge, different binaries may print different strings for the same resolution value.
- As with the compiled table, enum drift would silently corrupt reporting.

## Test/build signals
- Successful compilation of users without extra linkage requirements is the main signal this header is serving its intended lightweight role.
- Any mismatch would surface through inconsistent diagnostic text rather than through explicit runtime checks.
