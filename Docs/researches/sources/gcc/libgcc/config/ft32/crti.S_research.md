# Research: sources/gcc/libgcc/config/ft32/crti.S

## Purpose
This file opens the FT32 `.init` and `.fini` sections, providing the section entry labels into which other startup/finalization code can be linked.

## Important APIs/Data Structures
- Defines `_init` and `_fini` with ELF metadata.

## Control Flow
- The file only establishes the section labels; it does not emit a prologue beyond alignment and symbol setup.

## Dependencies
- Depends on FT32 ELF startup conventions.

## Integration Points
- Paired with `ft32/crtn.S`, which emits the return instructions that close the sections.

## Risks
- Small but linker-protocol sensitive.

## Test/Build Signals
- Linker/startup integration is the key signal.
