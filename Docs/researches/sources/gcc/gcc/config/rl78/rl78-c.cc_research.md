# Research: sources/gcc/gcc/config/rl78/rl78-c.cc

## Purpose
This is the RL78 C-front-end glue file. Its job is narrow: register RL78-specific named address spaces with the C family frontend.

## Important APIs/Data Structures
- `rl78_register_pragmas()` is the only function.
- It calls `c_register_addr_space ("__near", ADDR_SPACE_NEAR)` and `c_register_addr_space ("__far", ADDR_SPACE_FAR)`.
- Includes `c-family/c-common.h` for the frontend registration API.

## Control Flow
- When GCC invokes `REGISTER_TARGET_PRAGMAS` for RL78, this function runs and registers the two address-space qualifiers.
- There is no branching or local state.

## Dependencies
- Depends on RL78 address-space enums being defined consistently in the target configuration.
- Tied to C-family frontend infrastructure; the nearby `rl78_option_override` logic in `rl78.cc` explicitly restricts some address-space usage to C-family languages.

## Integration Points
- Frontend-visible integration point for user spellings `__near` and `__far`.
- Feeds later RL78 backend address-space logic such as pointer modes, conversions, and legality checks in `rl78.cc`.

## Risks
- Small file, but a mismatch between registered names and backend address-space handling would break user source compatibility.
- Since this is frontend-specific, behavior can diverge by language if other frontends do not expose equivalent qualifiers.

## Test/Build Signals
- C frontend tests that compile declarations using `__near` and `__far` are the direct signal.
- Breakage also appears in address-space lowering tests that depend on these qualifiers being recognized.
