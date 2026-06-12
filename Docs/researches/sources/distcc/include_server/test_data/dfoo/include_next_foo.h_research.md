# Research: sources/distcc/include_server/test_data/dfoo/include_next_foo.h

## Purpose
Exercises GCC-style `#include_next` handling using an angle-bracket include target.

## Important APIs/Data Structures
The sole directive is `#include_next <foo.h>`.

## Control Flow
Once this header is found, the next `foo.h` lookup must resume after the current directory in the include search list instead of restarting from the top.

## Dependencies
Depends on multiple `foo.h` candidates existing across the search path so `include_next` has observable behavior.

## Integration Points
This fixture is part of the include-server tests for nonstandard but widely used preprocessor extensions.

## Risks
Implementations that treat `include_next` like plain `include` can recurse or resolve the current header again, producing incorrect closures or loops.

## Test/Build Signals
Correct behavior is demonstrated by selecting a later `foo.h` rather than the current one.
