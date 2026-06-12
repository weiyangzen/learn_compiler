# Research: sources/ccache/src/ccache/macroskip.hpp
## Purpose
Defines the precomputed Boyer-Moore-Horspool skip table used when scanning source text for `__TIME__`, `__DATE__`, and `__TIMESTAMP__`.

## Important APIs/Data Structures
- `const uint32_t macro_skip[]` is a 256-entry table indexed by byte value.
- The file documents the generation script and the special character distances for the macro suffix pattern.

## Control Flow
- No runtime logic here; `hashutil.cpp` uses the table to jump ahead during scalar temporal-macro scanning.

## Dependencies
- Depends only on `cstdint`.

## Integration Points
- Consumed exclusively by the Boyer-Moore-Horspool scanner in `hashutil.cpp`.

## Risks
- The table is hand-embedded generated data; accidental edits would silently change macro-detection behavior and thus cache keys.

## Test/Build Signals
- The embedded generation recipe makes it easy to regenerate or verify in tests/tooling if needed.
