# Research: sources/gcc/gcc/config/vax/vax.h

## Purpose
This header defines the generic VAX target model: builtins, library and assembler defaults, register and stack layout, address-form rules, condition-code selection, and assembler output macros.

## Important APIs/data structures
- Front-end and driver macros: `TARGET_CPU_CPP_BUILTINS`, `ASM_SPEC`, `LIB_SPEC`, `TARGET_ELF`, `TARGET_BSD_DIVMOD`, and `TARGET_DEFAULT`.
- Register/ABI model: `FIRST_PSEUDO_REGISTER`, `FIXED_REGISTERS`, `CALL_USED_REGISTERS`, `FUNCTION_VALUE`, `LIBCALL_VALUE`, `CUMULATIVE_ARGS`, and `FUNCTION_PROFILER`.
- Addressing and mode macros: `MAX_REGS_PER_ADDRESS`, `CONSTANT_ADDRESS_P`, `LEGITIMATE_PIC_OPERAND_P`, `Pmode`, `FUNCTION_MODE`, and `SELECT_CC_MODE`.
- Assembler interface: `REGISTER_NAMES`, `ASM_DOUBLE_CHAR`, `ASM_OUTPUT_*` helpers, `PRINT_OPERAND`, and `PRINT_OPERAND_ADDRESS`.

## Control flow
- The header establishes the default target personality at preprocessing time, including VAX builtins and the Unix assembler/library model.
- Stack, frame, and return-value macros define the baseline ABI that `vax.cc` then realizes in executable hook code.
- Addressing macros describe what GCC may attempt before the backend's stricter address-validation helpers run.
- Assembler-output macros route operand and address formatting into functions declared in `vax-protos.h` and implemented in `vax.cc`.

## Dependencies
- Consumed by `vax.cc`, machine descriptions, and GCC core target logic.
- Depends on helper functions such as `legitimate_constant_address_p`, `vax_select_cc_mode`, `print_operand`, and `print_operand_address`.
- Some semantics are overridden by subtarget headers like `elf.h`, `linux.h`, and `openbsd.h`.

## Integration points
- `FUNCTION_PROFILER` uses `VAX_FUNCTION_PROFILER_NAME`, which ELF subtargets override.
- `LEGITIMATE_PIC_OPERAND_P` delegates to `vax_acceptable_pic_operand_p`, so generic operand acceptance is actually backend code-driven.
- Register and stack macros must align with prologue logic in `vax.cc` and condition-code modes from `vax-modes.def`.
- Subtargets selectively redefine types, assembler syntax, profiler naming, and ELF behavior on top of this base.

## Risks
- This header mixes ABI facts, assembler syntax, and optimization heuristics in macros, so changes can have wide, nonlocal effects.
- Addressing-related macros are particularly sensitive because they interact with reload, PIC, and VAX's rich addressing modes.
- Profiling, case-vector, and trampoline constants are ABI/toolchain-visible and cannot be changed casually.

## Test/build signals
- Because the header is foundational, most syntax or missing-symbol issues fail the VAX backend build quickly.
- Effective verification should cover predefined macros, addressing legality, operand printing, profiling entry sequences, and generic ABI expectations across subtargets.
