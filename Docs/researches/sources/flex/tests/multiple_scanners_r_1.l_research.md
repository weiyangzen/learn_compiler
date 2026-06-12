# Research: sources/flex/tests/multiple_scanners_r_1.l

## Purpose
This is the first reentrant C scanner in the multi-scanner coexistence test. It demonstrates that separate `yyscan_t` instances with distinct prefixes can maintain independent start-condition stacks.

## Important APIs / Data Structures
Important features are `%option header="multiple_scanners_r_1.h"`, `%option prefix="S1_"`, `%option reentrant`, start conditions `ON` and `OFF`, and reentrant state-stack calls `yy_push_state(..., yyscanner)` / `yy_pop_state(yyscanner)`.

## Control Flow
The lexical behavior mirrors the non-reentrant variant: `on` and `off` push states and return scanner-specific codes; ordinary characters return a neutral code; the next character in a secondary state pops back to `INITIAL`.

## Dependencies
It depends on `config.h`, reentrant generated scanner support, and the harness in `multiple_scanners_r_main.c`.

## Integration Points
Its generated header and APIs are consumed by the reentrant main harness, which creates separate scanner handles and scans separate strings concurrently.

## Risks
This file alone cannot detect scanner-handle misuse; that only appears in the harness. Semantic token validation is again secondary to coexistence.

## Test / Build Signals
Passing behavior means this scanner can run interleaved with another reentrant scanner instance in the same process without shared-state corruption.
