# Research: sources/bison/src/strversion.c

Purpose
- Converts dotted version strings into a compact integer encoding `MAJOR * 10000 + MINOR * 100 + MICRO` with strict validation and overflow checks.

Important APIs/Data Structures
- Exposes a single function, `strversion_to_int`.
- Uses `errno` and `INT_*_WRAPV` helpers to reject malformed or overflowing input.

Control Flow
- Parses the major component first and multiplies it by `10000`.
- Parses the minor component next, requiring `0 <= minor < 100`, multiplies it by `100`, and adds it to the result.
- Optionally parses a micro component with the same `< 100` bound.
- Returns `-1` on any parse error, range violation, or arithmetic overflow.

Dependencies
- Includes `system.h` for diagnostic-suppression macros and `intprops.h` for checked arithmetic.

Integration Points
- Suitable for `%require`-style version gating or any feature that compares Bison version strings numerically.

Risks
- Accepts only a narrow format and intentionally rejects extra text, negative components, and multi-digit minor/micro values outside `[0, 99]`.
- The encoding is convenient for comparison but not general enough for arbitrary semantic-version strings.

Test/Build Signals
- Build is simple C with checked-arithmetic helpers.
- Good tests should include valid two-part and three-part versions plus malformed strings, overflow cases, and out-of-range minor/micro values.
