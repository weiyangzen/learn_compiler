# Research: sources/flex/tests/mem.txt

## Purpose
This is the driving fixture for the scanner memory-allocation tests. It is designed specifically to force both start-condition stack growth and input-buffer growth so custom `yyalloc`/`yyrealloc`/`yyfree` hooks are exercised.

## Important APIs / Data Structures
The file has no APIs, but its structure is deliberate: a large run of opening parentheses, a large run of closing parentheses, and progressively larger `len=N` lines followed by zero strings of that length.

## Control Flow
A companion scanner first consumes enough `(` tokens to push around 200 states, then consumes `)` tokens to pop them, and finally reads increasingly large zero-runs so the backing input buffer must grow repeatedly.

## Dependencies
It depends on `mem_c99.l`, `mem_nr.l`, or `mem_r.l`, each of which instruments allocation behavior differently.

## Integration Points
This fixture is the core runtime stimulus for allocator hook tests. Its two-phase shape ensures both stack-related allocations and read-buffer reallocations occur in one input file.

## Risks
The expected state depth is mentioned in comments but not enforced by the fixture itself. If a scanner’s rules change, the same file may stop producing the intended reallocation profile.

## Test / Build Signals
Passing runs should show allocation/reallocation/free traces ending with zero outstanding allocations and `TEST RETURNING OK.`. Any leak report or pointer-tracking error indicates a runtime memory-management defect.
