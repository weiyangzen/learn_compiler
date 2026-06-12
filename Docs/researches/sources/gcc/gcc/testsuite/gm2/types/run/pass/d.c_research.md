# Research: sources/gcc/gcc/testsuite/gm2/types/run/pass/d.c

## Purpose
This C file implements the runtime half of a GNU Modula-2 type-layout interoperability test. It defines a tagged struct/union layout and exposes a validator routine that the Modula-2 side can call to confirm field mapping.

## Important APIs/Data Structures
- C typedef `this` containing `tag`, nested anonymous union/struct members, and trailing `final`.
- Local `assert(int v)` wrapper that calls `exit(1)` on failure.
- Exported function `d_test (this *s, int n, int v)` that inspects different fields based on selector `n`.

## Control Flow
- `d_test` switches on `n` from 1 through 7.
- Each case checks one concrete field path, including nested union members and the boolean-tagged inner union.
- Any mismatch terminates the process via `exit(1)`.

## Dependencies
- Includes `<stdbool.h>` for `bool` layout compatibility.
- Depends on a foreign binding from the Modula-2 side, declared in `d.def`.

## Integration Points
- Directly paired with `d.def`, which describes the same layout using `DEFINITION MODULE FOR "C"`.
- Serves as a binary-layout oracle for the Modula-2 record/variant mapping.

## Risks
- The test assumes the Modula-2 variant-record representation maps exactly onto this C struct/union shape.
- Boolean size and padding differences are platform-sensitive, so target ABI changes could affect results.
- `assert` is custom and process-fatal, so failures give minimal diagnostics.

## Test/Build Signals
- Directory `types/run/pass` indicates cross-language runtime layout validation should succeed.
- Successful execution means field offsets, variant overlays, and boolean handling match between C and Modula-2.
