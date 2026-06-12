# Research: sources/gcc/libgcc/config/libbid/_lt_td.c

## Purpose
This file exports the libgcc helper for decimal comparison on _Decimal128 operands.

## Important APIs/Data Structures
Uses `CMPtype` plus the width-appropriate decimal union before calling `__bid128_quiet_less`.

## Control Flow
The wrapper decodes operands, promotes decimal32 operands to BID64 if needed, calls `__bid128_quiet_less`, then reshapes the result into the libgcc helper contract used by comparison lowering. In this file it negates the compare primitive so true becomes `-1` and false becomes `0`.

## Dependencies
Depends on the common libbid headers and on the selected quiet comparison primitive for NaN and ordering semantics.

## Integration Points
Integrated into compiler lowering for decimal comparisons, where libgcc expects relation-coded integers rather than plain C booleans.

## Risks
The main local risk is return-value convention drift: these helpers intentionally do not all map true and false the same way, because libgcc callers interpret each family differently.

## Test/Build Signals
Build signals are the presence of `CMPtype` and the width-specific compare helper symbols. Runtime signals are correct branching behavior in code that lowers decimal comparisons through these helper names.
