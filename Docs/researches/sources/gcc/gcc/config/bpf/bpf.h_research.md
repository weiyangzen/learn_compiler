# Research: sources/gcc/gcc/config/bpf/bpf.h

## Purpose
This header defines the GCC target macros for eBPF. It specifies driver options, storage layout, type sizes, register file and classes, calling convention, assembler syntax, debugging defaults, stack model, and other ABI-facing properties.

## Important APIs/Data Structures
- Driver specs: `ASM_SPEC`, `LINK_SPEC`, `LIB_SPEC`, and `STARTFILE_SPEC`.
- `TARGET_CPU_CPP_BUILTINS()` delegates to `bpf_target_macros`.
- Storage and type macros define 64-bit word size, alignment rules, integer typedefs, signed `char`, and 32-bit `wchar_t`/`wint_t`.
- Register numbering includes real BPF registers `R0`-`R10` plus fake `ARG_POINTER` and pseudo `STACK_POINTER` registers.
- `enum reg_class { NO_REGS, R0, ALL_REGS, LIM_REG_CLASSES };` provides a deliberately small register-class lattice.
- Calling-convention macros define eliminable registers, five argument registers, `R0` return values, stack-growth policy, and outgoing-argument accumulation.
- Assembler-output macros define register names, alignment, BSS output, comment syntax, internal labels, and operand printers.

## Control Flow
- GCC reads this header when constructing the BPF target and consults its macros throughout parsing, RTL expansion, reload, and assembly emission.
- Many macros route control into out-of-line helpers in `bpf.cc`, including operand printing, address legitimacy, frame elimination offsets, and target builtins.
- By setting `PREFERRED_DEBUGGING_TYPE` to `BTF_DEBUG`, the header steers generic debugging defaults toward BTF.

## Dependencies
- Depends on helper declarations from `bpf-protos.h` and implementations in `bpf.cc`.
- Relies on option globals such as `TARGET_BIG_ENDIAN` and `asm_dialect`.
- Uses GCC generic macros and helpers for register generation, alignment, asm output, and libcall modeling.

## Integration Points
- Forms the macro contract consumed by the GCC target core and by the BPF implementation file.
- Couples directly with CO-RE support through debugging defaults and operand-printing hooks that understand backend-specific RTL.
- Guides machine-description code generation and assembler syntax selection.

## Risks
- The fake arg/stack pointer model is unusual; incorrect edits can break elimination or verifier-visible stack addressing.
- The minimal register-class structure depends on several assumptions in `bpf.cc` about address legality and function pointers.
- Changing typedef or alignment macros is ABI-visible for all generated BPF C code.

## Test/Build Signals
- ABI/codegen tests should verify argument registers, return registers, elimination offsets, and fake register disappearance in final assembly.
- Debug-info tests should confirm BTF is the preferred debugging mode.
- Assembly-output tests should cover label formatting, BSS output, register naming, and dialect-sensitive operand printing.
