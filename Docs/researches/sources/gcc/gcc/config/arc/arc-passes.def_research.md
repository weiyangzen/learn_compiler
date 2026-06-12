# Research: sources/gcc/gcc/config/arc/arc-passes.def

## Purpose
This file declares an ARC-specific pass-pipeline insertion. Its role is narrow but important: schedule a custom pass after generic delay-slot processing so ARC can convert annulled delay instructions into predicate-aware form before branch shortening.

## Important APIs/Data Structures
- `INSERT_PASS_AFTER(pass_delay_slots, 1, pass_arc_predicate_delay_insns)` is the only declaration.
- The inserted pass is constructed by `make_pass_arc_predicate_delay_insns`, declared in `arc-protos.h`.

## Control Flow
- During GCC pass-manager construction, this definition is read and the ARC pass is inserted immediately after `pass_delay_slots`.
- Later compilation runs execute the ARC pass in that position so branch-size computation sees the final predicate-aware delay-slot form.

## Dependencies
- Depends on GCC’s target pass-definition framework and on the ARC pass implementation provided elsewhere.
- Closely coupled to delay-slot and branch-shortening behavior in the ARC backend.

## Integration Points
- Affects the RTL optimization pipeline rather than frontend option handling.
- The placement after delay-slot processing is intentional and encodes a contract about when ARC-specific cleanup must happen.

## Risks
- Pass-order mistakes can lead to incorrect instruction sizing, especially if branch shortening runs before the annulled delay forms are normalized.
- Because the file is declarative and tiny, regressions are easy to overlook until late-stage code-generation tests fail.

## Test/Build Signals
- Successful pass registration in an ARC build is the first signal.
- Backend tests involving delay slots and branch shortening are the behavioral checks that confirm the chosen pass position remains correct.
