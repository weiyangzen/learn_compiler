# Research: sources/cmake/Source/kwsys/testString.c

## Purpose
`testString.c` validates the C character-classification and case-conversion functions exposed by `kwsys/String.h`.

## Important APIs/Data Structures
It exercises `kwsysString_isalnum`, `isalpha`, `isascii`, `isblank`, `iscntrl`, `isdigit`, `isgraph`, `islower`, `isprint`, `ispunct`, `isspace`, `isupper`, `isxdigit`, `tolower`, and `toupper`. The `MAKE_testString_` macro generates most of the classification tests.

## Control Flow
Each generated classification test compares the kwsys function against the C library function for ASCII values `0..127` and asserts that values `128..255` are rejected. The dedicated `tolower` and `toupper` tests verify ASCII-only case mapping over the full byte range. `testString` sets the C locale and runs every helper, OR-ing their failures together.

## Dependencies
The file depends on `String.h`, standard `<ctype.h>`, `<locale.h>`, and `<stdio.h>`. On Windows it replaces `isprint` with a POSIX-like wrapper that excludes tab to match kwsys expectations.

## Integration Points
`SystemTools.cxx` uses kwsys string helpers for tasks such as uppercasing drive letters and case-insensitive comparisons, so this test validates low-level primitives that are reused in path and environment logic.

## Risks
Locale interactions are intentionally constrained: the test expects kwsys classification to behave as an ASCII-safe wrapper rather than honoring high-byte locale-dependent classifications. Any attempt to make the kwsys API locale-sensitive would conflict with this contract.

## Test/Build Signals
A passing run requires exact parity with the C library for ASCII classifications, exact rejection for bytes above 127, and exact ASCII case-conversion behavior.
