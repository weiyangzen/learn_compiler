# Research: sources/gcc/gcc/m2/gm2-gcc/m2misc.h

## Purpose
`m2misc.h` declares a small set of gm2 utility, debugging, and warning helpers implemented in `m2misc.cc`.

## Important APIs/data structures
- Debugging APIs: `m2misc_DebugTree`, `m2misc_DebugTreeChain`, `m2misc_printStmt`.
- Diagnostic wrappers: `m2misc_cerror`, `m2misc_error`, `m2misc_warning_m2_dump_filter`.
- Uses GCC `tree` as the only structured input type.

## Control flow
- No runtime logic in the header.
- The interface splits naturally into dump/debug helpers and diagnostic helpers.

## Dependencies
- Requires prior visibility of GCC `tree`.
- Mirrors `m2misc.cc`; only partially overlaps with `m2misc.def`.

## Integration points
- Included by implementation files that need direct tree dumps or dump-filter warnings from C/C++ code.
- Complements the narrower Modula-2-facing definition module.

## Risks
- There is interface asymmetry with `m2misc.def`, which does not expose `m2misc_printStmt` or `m2misc_DebugTreeChain`.
- The utility naming is generic and can blur ownership compared with more focused module names.

## Test/build signals
- No tests here.
- Build correctness is simple: the header is thin and should fail fast if implementation signatures drift.
