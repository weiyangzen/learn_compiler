# Research: sources/gcc/libgcc/config/lm32/crtn.S

## Purpose
This file closes the LM32 `.init` and `.fini` function fragments started in `crti.S` by restoring the saved return address and returning.

## Important APIs/Data Structures
- The `.init` fragment reloads `ra`, pops the four-byte frame, and executes `ret`.
- The `.fini` fragment does the same for the finalization path.

## Control Flow
- At link time this object lands after other `.init`/`.fini` contributions, so execution falls into its epilogue once those contributions are done.
- Each fragment restores the exact stack shape that `crti.S` established and returns to the loader or caller.

## Dependencies
- The file depends on `crti.S` having created a matching four-byte frame containing `ra`.
- Correct linker ordering is part of the functional dependency, not just a build detail.

## Integration Points
- This object is the terminating half of LM32 constructor/destructor section glue.
- Without it, compiler-generated initialization code would not have a proper return path from `_init` or `_fini`.

## Risks
- Because the code is position-agnostic and tiny, the biggest risk is mismatched stack-frame assumptions relative to `crti.S` or injected section content.
- Startup bugs here can be difficult to trace because they manifest after constructor execution, at the point of returning from `_init` or `_fini`.

## Test/Build Signals
- Validation comes from correct execution of programs with global constructors/destructors on LM32.
- The object is also structurally validated by successful linking of standard crt sequences for the target.
