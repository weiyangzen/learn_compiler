# Research: sources/gcc/libgcc/config/fr30/crti.S

## Purpose
This file opens the FR30 ELF `.init` and `.fini` sections, creating the startup/destructor stack frame into which later linked code is inserted.

## Important APIs/Data Structures
- Defines `_init` and `_fini`.
- Uses FR30 prologue instructions `st rp, @-r15` and `enter #4`.

## Control Flow
- Each section entry saves the return pointer, establishes a small frame, and pads with `nop`s so the linker can begin inserting additional code on a 16-byte boundary.

## Dependencies
- Depends on FR30 ELF startup conventions and assembler syntax.

## Integration Points
- Paired with `fr30/crtn.S`, which emits the matching epilogues.

## Risks
- The alignment padding is intentional linker-facing structure; removing it would affect how inserted section code is laid out.

## Test/Build Signals
- Linker/startup behavior is the practical validation signal.
