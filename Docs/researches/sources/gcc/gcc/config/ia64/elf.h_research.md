# Research: sources/gcc/gcc/config/ia64/elf.h

## Purpose
This target header defines assembler, linker, and startup-file specs for the embedded `ia64-elf` configuration, with special handling for GNU versus Intel toolchains.

## Important APIs/Data Structures
- Toolchain-spec macros are the main API: `ASM_EXTRA_SPEC` or `ASM_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, and `ENDFILE_SPEC`.
- The conditionals key off `(TARGET_CPU_DEFAULT | TARGET_DEFAULT)` with `MASK_GNU_AS` and `MASK_GNU_LD`.

## Control Flow
All behavior is preprocessor-selected. One branch emits GNU assembler specs, the other Intel assembler specs; another branch selects linker behavior based on GNU versus Intel linker support. The startup/endfile override replaces generic `elfos.h` behavior with the standard Unix ELF `crti.o`/`crtn.o` sequence.

## Dependencies
The file depends on GCC driver spec processing, existing target-default bit definitions, and generic ELF support from surrounding IA-64 configuration headers.

## Integration Points
It plugs directly into the GCC driver layer for IA-64 ELF targets. Assembler invocation syntax, linker flags, and runtime object-file ordering all flow through these specs.

## Risks
Spec strings are fragile because they encode command-line policy in quoted mini-languages. Any mismatch between selected toolchain and emitted flags can break assembly, linking, or startup-file ordering.

## Test/Build Signals
There is no executable code here. Signals come from end-to-end driver behavior: successful assembler invocation under GNU and Intel tools, correct `-dn -N so` linker behavior where required, and correct startup object sequencing in linked binaries.
