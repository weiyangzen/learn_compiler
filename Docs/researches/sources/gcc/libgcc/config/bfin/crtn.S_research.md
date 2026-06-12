# Research: sources/gcc/libgcc/config/bfin/crtn.S

## Purpose
This file supplies the Blackfin-specific epilogue fragments for the `.init` and `.fini` sections. It is linked after other startup objects to close the function bodies that begin in `crti.S`.

## Important APIs/Data Structures
- `.init` epilogue: `unlink;`, conditional restore of `P5` or `P3`, `rts;`.
- `.fini` epilogue: same structure.
- ABI conditionals: `__ID_SHARED_LIB__`, `__BFIN_FDPIC__`.

## Control Flow
For both `.init` and `.fini`, the file tears down the frame with `unlink`, restores the ABI-specific saved register from the stack if one was pushed in `crti.S`, and returns with `rts`. It deliberately contains only the closing half of the section functions.

## Dependencies
- Must match the prologue behavior in `crti.S`.
- Depends on the same ABI macros `__ID_SHARED_LIB__` and `__BFIN_FDPIC__`.
- Uses Blackfin return and frame-teardown instructions.

## Integration Points
- Linked after the middle `.init`/`.fini` content and after `crti.S`, completing the startup/shutdown section functions.
- Shared-library mode restores the `P5` state that `crti.S` saved before adjusting it.

## Risks
- Any drift from the save policy in `crti.S` will mis-pop the stack or restore the wrong register.
- Since `.init` and `.fini` bodies are stitched together from multiple objects, bugs here surface as startup crashes far from the source site.

## Test/Build Signals
- `.ident "GNU C crtn.o"` and the presence of only section epilogues are the key CRT-build signals.
- The file’s minimal content confirms the intended split-CRT pattern: prologue in `crti.S`, body elsewhere, epilogue here.
