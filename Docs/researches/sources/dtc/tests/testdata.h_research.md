# Research: sources/dtc/tests/testdata.h

## Purpose
Provides canonical numeric, string, phandle, and address/size constants shared across the listed assembler and C tests. It keeps test expectations centralized so fixtures and assertions can refer to the same values.

## Important APIs/Data Structures
- Macro families include address/size tuples (`TEST_ADDR_*`, `TEST_SIZE_*`), scalar values (`TEST_VALUE_*`, `TEST_VALUE64_*`), phandles (`PHANDLE_*`), strings (`TEST_STRING_*`), character literals, and memory-region increments.
- `ASM_CONST_LL()` bridges C and assembler consumption so the same header can be included by both kinds of sources.
- There are no functions; the API surface is entirely preprocessor constants.

## Control Flow
- Declarative only: consuming sources include the header and compile expected values directly into assertions or assembler fixtures.
- The header uses `__ASSEMBLER__` to select a compatible constant form for assembly sources.

## Dependencies
- No direct includes; depends on the including translation unit to provide any needed integer types/macros.
- Shared by many listed C tests and by assembler sources that need consistent constants.

## Integration Points
- Ties together test fixtures such as `test01.asm` and C-side assertions in many `tests/*.c` files.
- Works alongside `tests.h`/`testutils.c` to keep expected serialized values aligned with harness logic.

## Risks
- Because many tests share these constants, a single value change can cause broad but correlated failures.
- The dual C/assembler usage means macro forms must stay portable across both preprocessors.

## Test/Build Signals
- shared helper consumed by many listed tests.
- This file is a fixture/helper; the signal is indirect through the tests that consume it.
