# Research: sources/gcc/gcc/rust/util/rust-mapping-common.h

## Purpose
This header defines the fundamental ID types and sentinel values shared by AST, HIR, and analysis mapping code in the Rust frontend.

## Important APIs/data structures
- Typedefs:
  - `CrateNum`
  - `NodeId`
  - `HirId`
  - `LocalDefId`
- `struct DefId { CrateNum crateNum; LocalDefId localDefId; ... }`
  - equality/inequality
  - ordering via packed 64-bit comparison
  - `as_string()`
- Sentinels:
  - `UNKNOWN_CRATENUM`
  - `UNKNOWN_NODEID`
  - `MAX_NODEID`
  - `UNKNOWN_HIRID`
  - `UNKNOWN_LOCAL_DEFID`
  - `UNKNOWN_DEFID`
- `std::hash<Rust::DefId>` specialization.

## Control flow
- This is mostly declarative.
- `DefId::operator<` builds a combined 64-bit key `(crateNum << 32) | localDefId` for map ordering.
- `as_string()` formats the two numeric components separated by a space.

## Dependencies
- Includes `rust-system.h`.

## Integration points
- `rust-canonical-path.h`, `rust-hir-map.h`, and other resolver/analysis code depend on these types to speak a common identity language.
- `Mappings` in `rust-hir-map.cc` uses all of these types extensively for registration and lookup.

## Risks
- `UNKNOWN_LOCAL_DEFID` is `0` while other unknown sentinels use max values, so callers must not assume a single sentinel pattern.
- The hash combines two `uint32_t` hashes by addition, which is simple but may create more collisions than stronger mixing.

## Test/build signals
- No tests are present.
- The widespread use of these typedefs means mistakes here would propagate immediately through compilation and map behavior.
