# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/bitint-78.c

## Purpose
This file checks extraction from several signed and unsigned `_BitInt` bit-field layouts with widths 156, 230, 412, and 486. The goal is to ensure field reads preserve the stored mathematical value regardless of neighboring 2-bit signed fields.

## Important APIs/Data Structures
The source defines six struct families: `S156`/`T156`, `U230`, `S412`/`T412`, and `U486`, with preinitialized global instances `s1` through `s12`. Helpers `f1` through `f6` each return one selected field from those structs.

## Control Flow
`main` conditionally calls the helpers for every enabled width family and compares the returned values to exact literals. It aborts on any mismatch.

## Dependencies
The file depends on C23 `_BitInt` bit-field layout and correct sign extension/zero extension when extracting fields into a full `_BitInt` return value.

## Integration Points
This is primarily a front-end and middle-end bit-field extraction regression. It complements `bitint-62.c` and `bitint-68.c` with more varied layouts and both signed and unsigned payloads.

## Risks
Possible failures include wrong field offset calculation, bad signedness when loading 2-bit neighbors, or accidental truncation when returning a field in a full-width `_BitInt`.

## Test/Build Signals
Success signal: every helper returns its expected constant and the runtime exits normally. Build signal: nested width guards progressively enable the larger struct families.
