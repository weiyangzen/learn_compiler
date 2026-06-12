# Research: sources/gcc/libgcc/config/microblaze/crtn.S

## Purpose
This file supplies the MicroBlaze `.init` and `.fini` epilogues that restore `r15`, pop the stack frame, and return from the startup wrappers opened in `crti.S`.

## Important APIs/Data Structures
- The `.init` fragment loads `r15` from the stack and uses `rtsd r15, 8` with a delayed `addik r1, r1, 8` to return.
- The `.fini` fragment is identical apart from section placement.
- Linux builds also carry `.note.GNU-stack` metadata.

## Control Flow
- After all injected `.init` or `.fini` section work completes, execution falls into these fragments.
- The delayed-return instruction and stack adjustment together restore the exact state established by `crti.S`.

## Dependencies
- The file depends on MicroBlaze delay-slot semantics and the eight-byte frame layout created in `crti.S`.
- It also participates in ELF stack metadata on Linux via `.note.GNU-stack`.

## Integration Points
- This is the terminating half of the MicroBlaze startup wrapper used around constructor and destructor code.
- Without it, the saved return address from `crti.S` would never be reloaded and `_init`/`_fini` would not return correctly.

## Risks
- Any disagreement with `crti.S` about frame size or saved-slot offset would globally break startup return behavior.
- Delay-slot misuse is a target-specific hazard here because the return and stack pop are intentionally split across two instructions.

## Test/Build Signals
- Successful execution of MicroBlaze binaries with static initialization is the primary runtime signal.
- Linux builds also implicitly validate the non-executable-stack metadata path.
