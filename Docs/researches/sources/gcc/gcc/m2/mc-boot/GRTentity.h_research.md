# Research: sources/gcc/gcc/m2/mc-boot/GRTentity.h

## Purpose
`GRTentity.h` declares an opaque grouping/key-association API used by the runtime to maintain sets of entities without exposing representation details.

## Important APIs/Data Structures
The header defines opaque `RTentity_Group` and exports `RTentity_InitGroup`, `RTentity_KillGroup`, `RTentity_GetKey`, `RTentity_PutKey`, `RTentity_DelKey`, and `RTentity_IsIn`. The API associates arbitrary `void *` entities with unsigned integer keys.

## Control Flow
There is no implementation here. The contract implies a mutable membership table where callers can create a group, insert entity/key pairs, query membership, and destroy the group.

## Dependencies
The only additional dependency is `GSYSTEM.h`.

## Integration Points
`GRTco.h` includes this header, so thread or scheduler internals likely use entity groups to track runtime objects. Within the listed subset there is no direct implementation to inspect.

## Risks
Because everything is `void *`, type safety is entirely external. The key lifetime and uniqueness rules are not documented in the header, and the absence of implementation in this subset means collision and ownership behavior are unknown from the provided files alone.

## Test/Build Signals
This is a pure declaration header. Build success depends on a matching implementation elsewhere in the project and on callers using consistent pointer identities for membership checks.
