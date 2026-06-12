# Research: sources/gcc/gcc/optabs.def

## Purpose
`optabs.def` is the declarative catalog of GCC "optabs": named operation-table entries that map generic compiler operations to machine-description patterns and optional libcall generators. It is data, not executable logic, and feeds code generation and optab table initialization elsewhere.

## Important APIs/data structures
- `OPTAB_CL`, `OPTAB_CD`, `OPTAB_NL`, `OPTAB_D`, `OPTAB_DC`, `OPTAB_VL`, `OPTAB_VC`, and related macros encode optab category, pattern name template, RTL code, libcall stem, and libcall generator.
- The category comments are the key schema: conversion (`C`), normal (`N`), direct (`D`), overflow (`V`), plus `X` variants for extra patterns.
- Pattern placeholders such as `$a`, `$b`, `$I`, `$F`, `$P`, and `$Q` encode mode matching rules used by the generators/initializers.

## Control flow
- There is no runtime control flow in this file.
- Downstream generators/readers consume the macro rows sequentially to build optab enums, lookup tables, code-to-optab mappings, and libcall metadata.
- Repeated rows for a single optab express alternative patterns across integer, floating, fixed-point, vector, atomic, and conditional forms.

## Dependencies
- Depends on the macro definitions and readers supplied by GCC build/generator code, not visible in this file.
- Semantic dependencies are the machine-description naming conventions and libcall helper names referenced in the rows.

## Integration points
- Integrates with optab initialization and query code via the optab names such as `add_optab`, `mov_optab`, `vec_perm_optab`, and atomic/sync optabs.
- `sources/gcc/gcc/optabs.h` consumes the resulting optab universe indirectly by declaring expansion helpers that operate on `optab` values.

## Risks
- The header comment highlights an ambiguity risk in pattern naming: names with `c` before scalar-mode suffixes can match unexpectedly.
- A bad placeholder or macro category can silently misclassify an operation, breaking libcall fallback or machine-pattern discovery.
- Because this is centralized declarative data, ordering and duplication mistakes can propagate widely.

## Test/build signals
- Primary build signal is successful generation/compilation of the optab-related sources that consume this table.
- No selftests are defined here; failures usually surface as generator errors, missing patterns, or backend expansion regressions.
