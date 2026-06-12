# Research: sources/gcc/libgcc/config/nds32/isr-library/vec_vid02.S

## Purpose
Defines the weak default interrupt vector stub for NDS32 vector ID 02. The stub occupies section `.nds32_vector.02` and intentionally loops forever so integrators can override the symbol with a real handler or detect unhandled vectors during bring-up.

## Important APIs/Data Structures
- Section `.nds32_vector.02` with execute/allocate flags.
- Symbol `_nds32_vector_02` declared weak and typed as a function.
- `.vec_size` directive, selected between 4 and 16 bytes depending on `__NDS32_ISR_VECTOR_SIZE_4__`.
- Local label `1` plus `j 1b`, which creates the terminal self-branch.

## Control Flow
At assembly time the file chooses its vector-slot width: 4 bytes with 2-byte alignment when `__NDS32_ISR_VECTOR_SIZE_4__` is enabled, otherwise 16 bytes with 4-byte alignment. The emitted function body contains only a local label followed by an unconditional backward jump to that same label, so execution never returns and never dispatches onward.

## Dependencies
- NDS32 assembler support for `.vec_size`, alignment directives, and the `j` instruction.
- Build-time macro `__NDS32_ISR_VECTOR_SIZE_4__` to match the target architecture’s vector-slot contract.
- Link-time vector-table placement logic that collects `.nds32_vector.02` into the final image.

## Integration Points
This file supplies the default contents for vector slot 02. Platform code can override `_nds32_vector_02` with a strong definition, or higher-level ISR libraries can replace the default infinite loop with generated entry glue. Its section name and vector-size directive must match the rest of the vector table.

## Risks
If a real handler is not linked in, hitting vector 02 traps the CPU in an infinite loop, which is useful for debugging but fatal in production. The file also relies on the correct vector-size macro; a mismatch with the hardware’s vector table layout would misplace subsequent slots.

## Test/Build Signals
There are no local tests. Useful signals are successful assembly under both vector-size configurations, correct section placement in the linked image, and board-level testing that confirms an unoverridden vector 02 lands in this stub rather than falling through into adjacent vector memory.
