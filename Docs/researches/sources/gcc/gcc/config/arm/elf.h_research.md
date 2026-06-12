# Research: sources/gcc/gcc/config/arm/elf.h

## Purpose
This header provides the generic ARM ELF object-format configuration. It establishes assembler and linker specs, section placement rules, constructor/destructor hooks, and ELF-specific code generation defaults that other ARM OS headers extend or override.

## Important APIs/data structures
- Core spec macros: `SUBTARGET_CPP_SPEC`, `SUBTARGET_EXTRA_SPECS`, `SUBTARGET_EXTRA_ASM_SPEC`, `SUBTARGET_ASM_FLOAT_SPEC`, `ASM_SPEC`, `LINK_SPEC`, `TARGET_DEFAULT`.
- Assembly hooks: `ASM_DECLARE_FUNCTION_NAME`, `ASM_DECLARE_FUNCTION_SIZE`, `ASM_OUTPUT_ALIGN`, `TARGET_ASM_CONSTRUCTOR`, `TARGET_ASM_DESTRUCTOR`.
- Placement and relocation policies: `JUMP_TABLES_IN_TEXT_SECTION`, `NEED_PLT_RELOC`, `NEED_GOT_RELOC`, `GOT_PCREL`.
- Local symbol and formatting details: `LOCAL_LABEL_PREFIX`, `TYPE_OPERAND_FMT`.

## Control flow
Preprocessor conditions select defaults and hook behavior:
- Requires `OBJECT_FORMAT_ELF` to already be active.
- Builds assembler command lines from endian, CPU, float, Thumb-interwork, FPU, and subtarget fragments.
- Computes jump-table section placement from Thumb mode, size optimization, PIC, and `target_pure_code`.
- Suppresses certain libgcc helper objects for matching multilib/ISA configurations.

## Dependencies
- Depends on generic ELF support headers having been included first.
- Relies on ARM backend hooks such as `arm_asm_declare_function_name`, `ARM_OUTPUT_FN_UNWIND`, `arm_elf_asm_constructor`, and `arm_elf_asm_destructor`.
- Uses global compiler flags like `flag_pic`, `optimize_size`, and Thumb/pure-code target predicates.

## Integration points
- Acts as the base ELF layer for many ARM targets in this subset, including Linux, NetBSD, FreeBSD-derived setups, and unknown-elf configurations.
- Feeds driver specs, assembler output, and libgcc selection behavior.
- Coordinates with unwinding and constructor/destructor emission used by runtime and linker components.

## Risks
- `ASM_SPEC` and `LINK_SPEC` are assembled from many fragment macros, so include order and downstream overrides are error-prone.
- Jump-table placement policy is intentionally nuanced; changes can affect performance, correctness for pure code, and range/packing behavior.
- The libgcc suppression block must stay synchronized with matching conditions in libgcc source and makefiles.

## Test/build signals
- Target assembly output tests validate function directives, alignment, constructor/destructor emission, and jump-table placement.
- Specs tests confirm correct propagation of endianness, float, and FPU flags.
- Multilib and libgcc build coverage is important because of the explicit helper suppression hack.
