# Research: sources/gcc/gcc/config/vax/elf.h

## Purpose
This header specializes the generic VAX target for ELF environments. It switches naming conventions, exception-handling conventions, PIC defaults, and profiler symbol choices to match ELF toolchains and unwind expectations.

## Important APIs/data structures
- ELF enablement via `TARGET_ELF 1`.
- Register naming overrides through `REGISTER_PREFIX` and `REGISTER_NAMES`.
- ELF-specific ABI/type choices via `SIZE_TYPE`, `PTRDIFF_TYPE`, and `VAX_FUNCTION_PROFILER_NAME`.
- Exception/unwind macros: `EH_RETURN_DATA_REGNO`, `EH_RETURN_STACKADJ_RTX`, `EH_RETURN_HANDLER_RTX`, `ASM_PREFERRED_EH_DATA_FORMAT`, and `ASM_OUTPUT_DWARF_PCREL`.
- PIC and cc1 policy macros: `SUBTARGET_OVERRIDE_OPTIONS`, `VAX_CC1_AND_CC1PLUS_SPEC`, `VAX_CC1_SPEC`, `VAX_CC1PLUS_SPEC`, and `ASM_SPEC`.

## Control flow
- The file first flips the target into ELF mode and rewrites register spelling to `%r0` style names.
- It then changes ABI-affecting details for profiling and struct return behavior, removing `PCC_STATIC_STRUCT_RETURN` to favor re-entrant conventions.
- Unwind support is redirected to DWARF/PC-relative EH by reserving frame slots and mapping EH data/handler locations into specific frame-pointer-relative memory cells.
- PIC handling is tightened by `SUBTARGET_OVERRIDE_OPTIONS` and `NO_EXTERNAL_INDIRECT_ADDRESS`, which together disable function CSE under PIC and restrict certain external symbol address forms.
- The cc1 specs force PIC on unless explicitly disabled, including for LTO-driven recompilations.

## Dependencies
- Layers on top of generic VAX definitions from `vax.h`.
- Assumes GCC DWARF EH infrastructure, relocation emitters, and VAX frame layout semantics from `vax.cc`.
- References generic macros such as `DW_EH_PE_pcrel`, `FRAME_POINTER_REGNUM`, `flag_pic`, and `integer_asm_op`.

## Integration points
- `SUBTARGET_OVERRIDE_OPTIONS` is consumed by `vax_option_override` in `vax.cc`.
- `NO_EXTERNAL_INDIRECT_ADDRESS` changes the behavior of PIC-address validation code in `vax.cc`, especially `vax_acceptable_pic_operand_p` and address legitimacy helpers.
- The unwind macros define how generic EH code communicates with VAX prologue/epilogue layout.
- The ELF-specific `ASM_SPEC` overrides the generic Unix assembler spec from `vax.h`.

## Risks
- PIC and external-symbol restrictions are easy to weaken accidentally, which can produce relocations that assemble but fail under ELF shared-library rules.
- The unwind slot definitions are tightly coupled to frame layout; any mismatch can break exception propagation or stack unwinding silently.
- Because this file overrides generic macros rather than defining independent code paths, include-order assumptions matter.

## Test/build signals
- Build-time failures should surface quickly if macro names or EH expressions drift from GCC core expectations.
- Runtime-sensitive validation should focus on PIC code generation, shared-library references, exception handling, and profiler symbol emission on ELF VAX targets.
- Register-name changes here also affect assembly printing, so assembler acceptance is a practical signal after rebuild.
