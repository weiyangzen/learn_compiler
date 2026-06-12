# Research: sources/gcc/gcc/config/lm32/lm32-protos.h

## Purpose
This header declares the exported helper functions for the LatticeMico32 backend. It is the prototype surface used by LM32 machine description code and shared backend components.

## Important APIs/Data Structures
The declarations cover return-value policy (`lm32_return_in_memory`, `lm32_return_addr_rtx`), object and asm emission (`lm32_declare_object`, `lm32_print_operand`, `lm32_print_operand_address`), frame handling (`lm32_expand_prologue`, `lm32_expand_epilogue`, `lm32_compute_initial_elimination_offset`, `lm32_can_use_return`), block moves and branches (`lm32_expand_block_move`, `lm32_expand_scc`, `lm32_expand_conditional_branch`), and PIC/address helpers (`nonpic_symbol_mentioned_p`, `lm32_legitimize_pic_address`, `lm32_move_ok`).

## Control Flow
There is no executable flow inside the header, but these prototypes define the control surface that LM32 code generation uses for prologue/epilogue expansion, operand printing, PIC materialization, and conditional lowering.

## Dependencies
The file depends on GCC core types such as `tree`, `rtx`, `machine_mode`, and `HOST_WIDE_INT`. It is tightly coupled to the LM32 backend implementation that provides the actual definitions.

## Integration Points
It acts as the link contract between `lm32.cc`, `lm32.h`, and generated machine-description code. The prototypes let target macros and MD patterns call into hand-written backend routines without circular inclusion of implementation files.

## Risks
As a prototype-only header, the main risk is signature mismatch against the implementation or changing GCC hook expectations. Because many declarations are used in generated code paths, drift can quickly turn into build failures.

## Test/Build Signals
Successful LM32 backend compilation is the first signal. Functional signals come from LM32 tests exercising prologues, PIC address formation, operand printing, block moves, return-value placement, and conditional branch lowering.
