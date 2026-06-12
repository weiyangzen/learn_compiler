# Research: sources/gcc/gcc/config/elfos.h

## Purpose
Provides GCC's generic ELF object-format configuration. It is the shared baseline for many targets that want standard ELF symbol naming, section handling, common-data emission, debug defaults, and assembler directives.

## Important APIs/Data Structures
- `TARGET_OBJFMT_CPP_BUILTINS()` defines `__ELF__`.
- Core object-format macros: `USER_LABEL_PREFIX`, `OBJECT_FORMAT_ELF`, `NO_DOLLAR_IN_LABEL`, `MAX_OFILE_ALIGNMENT`.
- Assembly emission hooks/macros: `ASM_GENERATE_INTERNAL_LABEL`, `ASM_OUTPUT_ALIGNED_COMMON`, `ASM_OUTPUT_ALIGNED_LOCAL`, `ASM_OUTPUT_CASE_LABEL`, `ASM_WEAKEN_LABEL`.
- Section selection hooks: `TARGET_ASM_NAMED_SECTION`, `TARGET_ASM_SELECT_SECTION`, `TARGET_ASM_SELECT_RTX_SECTION`.
- Debug defaults: `DWARF2_DEBUGGING_INFO`, `CTF_DEBUGGING_INFO`, `BTF_DEBUGGING_INFO`, `PREFERRED_DEBUGGING_TYPE`.

## Control Flow
No runtime control flow exists here. GCC consumes the definitions during:
1. Preprocessing builtin setup.
2. RTL/varasm section selection.
3. Final assembly emission for labels, common objects, string data, `.init`/`.fini`, and symbol attributes.

## Dependencies
- Depends on GCC core helpers such as `assemble_name`, `targetm.asm_out.*`, `default_elf_*`, and `sprint_ul`.
- Assumes ELF-capable assemblers and linkers that understand `.section`, `.type`, `.size`, `.weak`, `.zero`, and `.comm`.
- Feature-guards optional subsection ordering with `HAVE_GAS_SUBSECTION_ORDERING`.

## Integration Points
- Included by many OS/CPU headers as the generic ELF layer beneath target-specific overrides.
- Feeds directly into GCC assembler output and data layout logic.
- Establishes conventions other headers selectively override, such as readonly section names or alignment limits.

## Risks
- This file is central infrastructure; a macro regression would fan out across many targets.
- Assembler syntax assumptions are broad but not universal, so ports must override where vendor assemblers differ.
- Alignment and section defaults can silently change ABI or object size characteristics.

## Test/Build Signals
- Strong signals come from full ELF-target bootstraps and assembly/link regression tests.
- Relevant coverage includes weak symbols, common/local data emission, jump-table placement, `.init/.fini` handling, and debug format generation.
