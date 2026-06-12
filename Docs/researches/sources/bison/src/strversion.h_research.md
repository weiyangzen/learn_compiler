# Research: sources/bison/src/strversion.h

Purpose
- Declares the public conversion function for turning dotted version strings into sortable integers.

Important APIs/Data Structures
- Declares `int strversion_to_int(char const *version);`.
- Documents the numeric encoding and the `-1` error result.

Control Flow
- The header implies a single pure conversion step from string input to integer output with no retained state.

Dependencies
- Requires only standard integer and pointer types visible to C callers.

Integration Points
- Intended for callers that need fast version comparisons without reparsing strings repeatedly.

Risks
- The compact encoding assumes minor and micro components are two digits each, so callers must not treat it as a general semantic-version library.

Test/Build Signals
- Minimal build surface.
- Tests should align with the documented examples `"3.7.4" -> 30704` and `"3.8" -> 30800`.
