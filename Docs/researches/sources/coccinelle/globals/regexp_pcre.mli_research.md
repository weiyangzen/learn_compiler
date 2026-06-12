# Research: sources/coccinelle/globals/regexp_pcre.mli

## Purpose
This interface exposes the PCRE-capable implementation of the abstract regexp API.

## Important APIs/Data Structures
- Abstract `regexp` type.
- Backend toggle ref `pcre_support`.
- `regexp` and `string_match`.

## Control Flow
The interface mirrors `regexp.mli`, allowing this implementation to be substituted transparently.

## Dependencies
It exposes no concrete dependency details beyond the abstract type.

## Integration Points
This module likely backs the build configuration where PCRE syntax support is enabled by default.

## Risks
The interface does not reveal the internal handle table used for comparability, so users need to treat compiled values as opaque.

## Test/Build Signals
Compatibility with `regexp.mli` is the build-level signal; runtime semantics need direct matching tests.
