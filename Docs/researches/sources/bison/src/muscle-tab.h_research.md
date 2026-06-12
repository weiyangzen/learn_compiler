# Research: sources/bison/src/muscle-tab.h

## Purpose
This header defines the public contract for Bison's muscle table and `%define` metadata layer. It tells the rest of the frontend how to populate skeleton variables, query user-defined configuration, append code/location fragments, and output the accumulated M4 environment.

## Important APIs/Data Structures
Key types are `muscle_kind` and `muscle_percent_define_how`. The header exports `muscle_obstack`, insertion/query/free functions, location/code append helpers, `%define` read/write helpers, `%code` growth, and `muscles_m4_output`. It also provides convenience macros like `MUSCLE_INSERT_INT`, `MUSCLE_INSERT_STRING`, and `MUSCLE_INSERT_C_STRING`.

## Control Flow
There is no runtime algorithm here, but the API implies a lifecycle: initialize the muscle table, populate or query keys while reading and analyzing the grammar, then emit all muscles near code generation and free the structure during shutdown.

## Dependencies
The header depends on `<quotearg.h>` and `location.h`, because many helpers accept source locations or use quoting-aware insertion macros.

## Integration Points
This interface is used across option parsing, grammar reading, LALR/IELR configuration, and output generation. In particular, `output.c` consumes the values inserted through these helpers to drive M4 skeleton expansion.

## Risks
The API mixes low-level storage primitives with higher-level `%define` semantics, so it is easy for callers to use the wrong layer. The macros also hide escaping behavior differences between raw strings, M4-escaped strings, and C+M4 escaped strings, which matters for generated code correctness.

## Test/Build Signals
`local.mk` includes this header and its implementation in the main binary. Good integration signals are correct `%define` defaults, valid generated `m4_define` content, and accurate location metadata when output code includes sync lines or diagnostics.
