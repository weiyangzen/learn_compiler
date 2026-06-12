# Research: sources/gcc/libgcc/config/mcore/crti.S

## Purpose
This file opens the MCore `.init` and `.fini` sections by creating a small stack frame and saving the return address so linked-in initialization code has a callable wrapper.

## Important APIs/Data Structures
- It defines `_init` and `_fini` as global function symbols in their respective sections.
- Both prologues subtract 16 bytes from `r0` and save `r15` at offset 12.
- Padding `nop` instructions are part of the file's section layout contract.

## Control Flow
- The `.init` entry creates the frame, stores the return address, and then leaves alignment-preserving `nop`s so the linker can append additional init code on a 16-byte boundary.
- The `.fini` half repeats the same prologue and padding pattern for finalization content.

## Dependencies
- The file depends on MCore ABI register roles and on `crtn.S` to provide matching epilogues.
- Its linker-facing alignment comments are part of the design dependency, not just documentation.

## Integration Points
- This is startup glue for ELF-based MCore systems and is meant to wrap constructor/destructor section content inserted by other crt objects.
- The deliberate padding helps the linker place appended code with predictable alignment.

## Risks
- If linker assumptions about section alignment change, the fixed `nop` padding here may stop serving its intended purpose.
- Any disagreement with `crtn.S` about frame size or saved-register placement would break return from startup code globally.

## Test/Build Signals
- Validation comes from correct execution of MCore binaries with global constructors/destructors and from successful crt linkage.
- Alignment-sensitive startup regressions are the most target-specific behavior worth testing here.
