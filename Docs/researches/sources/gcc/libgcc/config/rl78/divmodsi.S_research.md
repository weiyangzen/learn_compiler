# Research: sources/gcc/libgcc/config/rl78/divmodsi.S

## Purpose
This file implements 32-bit signed and unsigned divide/modulo helpers for RL78, selecting among hardware-assisted and pure-software strategies depending on the chip variant.

## Important APIs/Data Structures
- Exported helpers:
  - `___divsi3`, `___modsi3`
  - `___udivsi3`, `___umodsi3`
- Implementation families:
  - `__RL78_MUL_G14__`: uses `divwu`.
  - `__RL78_MUL_G13__`: uses the divide peripheral via `MDAL/MDAH/MDBL/MDBH/MDCL/MDCH/MDUC`.
  - `__RL78_MUL_NONE__`: falls back to a generic multiword restoring-division template.
- Shared hardware-register macros and negation macros for the G13 path.

## Control Flow
- G14 signed division/modulo normalizes 32-bit signs across `BCAX` and `HLDE`, disables interrupts around `divwu`, and then negates quotient or remainder as needed.
- G14 unsigned helpers are thin wrappers around `divwu`, returning either quotient or remainder registers.
- G13 path writes operands into peripheral registers, starts division by setting `DIVST`, polls for completion, and reads quotient or remainder back; signed variants negate operands/results around that sequence.
- No-hardware path defines a larger generic software divider that aligns a 32-bit denominator and subtracts while shifting quotient state across multiple registers.

## Dependencies
- Depends on `vregs.h`.
- Hardware paths depend on RL78 divide instruction/peripheral semantics and documented errata workarounds via interrupt masking.

## Integration Points
- Primary SImode divide/mod runtime for RL78-generated code.
- Shared source for several RL78 subarchitectures with materially different hardware capabilities.

## Risks
- Multiword sign normalization is complex and register-dense; subtle borrow/carry mistakes would only show up on edge cases.
- The G13 hardware-register addresses intentionally contradict documentation per comments, so “fixing” them casually would break runtime behavior.
- The software fallback is long and macro-heavy, making maintenance difficult.

## Test/Build Signals
- Must validate signed and unsigned 32-bit divide/mod across all hardware configurations, including `INT_MIN`-style cases, remainder sign behavior, and interrupt-safe hardware divide execution.
