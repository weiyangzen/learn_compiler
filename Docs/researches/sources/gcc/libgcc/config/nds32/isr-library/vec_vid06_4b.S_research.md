# Research: sources/gcc/libgcc/config/nds32/isr-library/vec_vid06_4b.S

## Purpose
Defines the 4-byte-vector-only weak default interrupt stub for NDS32 vector ID 06. It provides a dedicated `_4b` symbol name for builds that want the vector table expressed explicitly as 4-byte entries.

## Important APIs/Data Structures
- Section `.nds32_vector.06` with execute/allocate flags.
- Symbol `_nds32_vector_06_4b` declared weak and typed as a function.
- Fixed `.vec_size 4` directive and `.align 2` alignment.
- Local label `1` plus `j 1b` infinite loop body.

## Control Flow
The file emits a single 4-byte vector-slot definition unconditionally: it selects section `.nds32_vector.06`, sets the vector size to 4 bytes, aligns the slot on a 2-byte boundary, then defines `_nds32_vector_06_4b` as a function whose entire body is an unconditional branch back to its own local label. Execution therefore spins forever unless the weak symbol is overridden at link time.

## Dependencies
- NDS32 assembler support for `.vec_size`, alignment directives, and the `j` instruction.
- Link-time collection of section `.nds32_vector.06` into a 4-byte vector table.
- Consumers that specifically reference the `_nds32_vector_06_4b` naming convention.

## Integration Points
This file is the fixed-width counterpart to `vec_vid06.S`. It fits build flows that separate the generic vector stub set from a dedicated 4-byte-vector variant, while preserving the same section slot number 06. Overriding code must provide a strong definition of `_nds32_vector_06_4b` if it wants real dispatch behavior.

## Risks
As with the non-suffixed vector stubs, any unhandled interrupt reaching vector 06 will dead-loop. Because this variant hardcodes 4-byte vector slots, using it in an image whose architecture expects 16-byte slots would produce a malformed table even if the symbol names resolve.

## Test/Build Signals
The basic signal is successful assembly and placement into a 4-byte vector table. Integration tests should confirm that vector slot 06 resolves to `_nds32_vector_06_4b` in the intended configuration and that a strong override replaces the weak default cleanly.
