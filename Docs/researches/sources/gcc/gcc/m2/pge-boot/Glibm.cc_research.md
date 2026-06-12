# Research: sources/gcc/gcc/m2/pge-boot/Glibm.cc

## Purpose
This file wraps selected libm functions behind gm2-specific `libm_*` names. It provides direct mathematical primitives to the bootstrap runtime without additional policy.

## Important APIs/Data Structures
Implemented exports include power, square root, asin, atan, atan2, sin, cos, tan, floor, exp, and log families for `double`, `float`, and `long double`. There are no local structs, globals, or helper layers.

## Control Flow
Every function is a direct one-line forward to the corresponding host math routine. There is no local branching, caching, or error handling.

## Dependencies
The file includes `config.h`, `system.h`, and `Glibm.h`, and relies entirely on the host math library for implementation. It does not call other gm2 runtime modules.

## Integration Points
`GStringConvert.cc` depends on this wrapper layer rather than calling libm directly. The file complements `Gcbuiltin.cc` by offering a second math-oriented naming surface.

## Risks
The implementation only covers a subset of what the header declares; for example, `acos`, `ceil`, and `exp10` families are declared in the header but not implemented here. That mismatch can produce unresolved symbols if consumers assume the header is fully backed by this file alone.

## Test/Build Signals
Basic numerical equivalence tests against host libm are sufficient for implemented functions. Link-time coverage against the full declared header surface is important because declaration/implementation drift is visible in this subset.
