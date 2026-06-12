# Research: sources/gcc/libgcc/config/arc/crtn.S

## Purpose
This file emits the closing half of ARC `.init` and `.fini`, restoring `blink` and returning.

## Important APIs/Data Structures
It uses `pop_s blink` and `j_s [blink]`, plus the RF16 object attribute when appropriate.

## Control Flow
For both `.init` and `.fini`, it restores `blink` and jumps through it.

## Dependencies
It depends on the prologue contract established by `crti.S` and on ARC assembler support.

## Integration Points
This file completes the startup wrapper pair used by linked ARC executables.

## Risks
Any mismatch with `crti.S` would break startup/finalization control flow.

## Test/Build Signals
The signal is correctly returning `.init`/`.fini` wrappers in linked ARC programs.
