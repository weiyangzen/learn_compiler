# Research: sources/gcc/gcc/config/arm/arm_acle_builtins.def

## Purpose
`arm_acle_builtins.def` is a declarative builtin inventory for ARM ACLE support in GCC. It enumerates builtin names, abstract signature families, and result classes so another compilation unit can generate registrations, enums, or overload tables from a single source list.

## Important APIs/Data Structures
- The file is structured entirely as repeated `VAR1(...)` invocations.
- The first argument encodes a builtin family such as `UBINOP`, `BINOP`, `TERNOP`, `CDP`, `LDC`, `MCR`, `MRRC`, `BSWAP`, `SAT_BINOP_UNSIGNED_IMM`, `SAT_OCCURRED`, and `SET_SAT`.
- The second argument is the logical builtin name, for example `crc32b`, `mcrr2`, `smlad`, `ssat16`, or `rbit`.
- The final token indicates the core mode/result family such as `si`, `di`, or `void`.

## Control Flow
- There is no executable control flow in the file itself; its control flow is macro expansion in the including translation unit.
- The list is grouped by capability area: CRC and coprocessor builtins first, then SIMD32/DSP operations, then saturation/Q-bit helpers, then additional signed/unsigned SIMD arithmetic and bit-manipulation entries.
- Consumers can redefine `VAR1` to turn the table into enums, descriptors, builtin declarations, or dispatch metadata.

## Dependencies
- The file assumes the includer has defined `VAR1`.
- It also assumes the includer understands the abstract family tags and mode tokens.
- Semantic alignment is required with the wrappers in `arm_acle.h` and with backend builtin implementations.

## Integration Points
- Backend builtin-registration code likely includes this file multiple times under different macro definitions.
- `arm_acle.h` is the user-facing wrapper layer for many of the builtins listed here.
- Target feature logic in `arm.h` influences when many of these builtins should be exposed or accepted.

## Risks
- The file is data-driven, so ordering and exact tokens matter more than comments suggest.
- A signature-family mismatch here can create subtle frontend/backend disagreement without obvious local errors.
- The table covers architecture-specific intrinsics with similar names; accidental duplication or omission would be hard to spot manually.

## Test/Build Signals
- Build failures would appear where the file is macro-expanded if a token, arity, or family name becomes invalid.
- Functional tests should verify that each listed builtin can be declared/resolved when its feature is enabled and rejected otherwise.
- Synchronization tests against `arm_acle.h` wrappers are useful because this file contains the authoritative builtin name inventory.
