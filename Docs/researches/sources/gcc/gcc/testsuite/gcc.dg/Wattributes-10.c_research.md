# Research: sources/gcc/gcc/testsuite/gcc.dg/Wattributes-10.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/86453 - error: type variant differs by TYPE_PACKED in free_lang_data since r255469 }
- It is a minimal front-end diagnostic check around recognized, unrecognized, or conflicting attributes.

## Important APIs/Data Structures
- Functions under test: test.
- Data structures: struct S.
- Macros driving the scenario: A.
- Attributes in play: aligned (16, packed, packed, aligned (16.

## Control Flow
- The file is mostly declaration-driven: it declares one or more attributes on functions, objects, or fields and expects the front end to either accept them silently or emit a specific warning.
- `test` then uses compile-time assertions via the `A` macro and `__alignof__` to prove ignored or conflicting attributes did not accidentally change layout semantics.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- These cases integrate primarily with attribute parsing, canonical type construction, alias or ifunc resolution, and diagnostic option handling.

## Risks
- Diagnostics are checked partly by wording and location, so macro-expansion tracking is disabled in some cases to keep messages stable.
- Attribute diagnostics are wording-sensitive and can shift when the compiler changes how it prints normalized attribute or type forms.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -Wall -ftrack-macro-expansion=0.
- Additional conditional options: -fno-common.
- Diagnostic expectations present: warning=3, error=1.
