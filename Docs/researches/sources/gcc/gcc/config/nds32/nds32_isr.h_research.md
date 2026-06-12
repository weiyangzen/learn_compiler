# Research: sources/gcc/gcc/config/nds32/nds32_isr.h

## Purpose
This header describes the NDS32 interrupt/exception handler ABI. It gives users the handler attribute values, register-save layouts, floating-point context layouts, full saved-context structure, vector numbers, and convenience attribute macros for declaring handlers.

## Important APIs/data structures
- Handler mode macros: `NDS32_READY_NESTED`, `NDS32_NESTED`, `NDS32_NOT_NESTED`, `NDS32_CRITICAL`.
- Save policy macros: `NDS32_SAVE_CALLER_REGS`, `NDS32_SAVE_ALL_REGS`.
- Register table structs: `NDS32_GPR32`, `NDS32_GPR16`, `NDS32_REG32_TAB`, `NDS32_REG16_TAB`.
- Extra context structs: `NDS32_DX_TAB`, `NDS32_FSR8/16/32`, `NDS32_DSR4/8/16/32`, `NDS32_FPU8/16/32/64_TAB`.
- Full saved state container: `NDS32_CONTEXT`, conditionally including FPU, DX, IFC, and reduced-register layouts.
- Vector constants such as `NDS32_VECTOR_RESET`, `NDS32_VECTOR_SYSCALL`, and `NDS32_VECTOR_INTERRUPT_HW0` through `HW63`.
- Attribute helpers: `NDS32ATTR_RESET`, `NDS32ATTR_EXCEPT`, `NDS32ATTR_INTERRUPT`, `NDS32ATTR_ISR`.

## Control flow
This file is also declarative. Its control relevance comes from describing how compiler-generated ISR prologues/epilogues and user handlers agree on saved register layout. Conditional compilation selects different context layouts based on target macros like FPU configuration and reduced-register mode.

## Dependencies
- Depends on target macros such as `__NDS32_EB__`, `NDS32_EXT_FPU_CONFIG_*`, `__NDS32_DX_REGS__`, `__NDS32_EXT_IFC__`, `__NDS32_REDUCED_REGS__`, and `__NDS32_REDUCE_REGS`.
- Depends on GCC supporting target-specific attributes `reset`, `exception`, and `interrupt`.

## Integration points
- Used by low-level OS, RTOS, runtime, or bare-metal code that implements interrupt handlers, syscall handlers, or context switching.
- Must match the backend’s actual handler ABI and stack frame layout exactly.
- Complements the intrinsic header, whose builtins are referenced in the comments for IPC and system-register handling.

## Risks
- Layout mismatches between this header and compiler-generated handler code would corrupt context restore.
- Endianness-dependent FPU field ordering is easy to misuse if external code assumes a different physical layout.
- Conditional members in `NDS32_CONTEXT` make cross-configuration binary assumptions unsafe.

## Test/build signals
- Include guard `_NDS32_ISR_H`.
- Good signals are compile tests for each attribute macro and ABI tests that validate saved register offsets against generated assembly.
- The extensive comments indicate intended use for syscalls and context switching, so integration tests in runtime code are important.

