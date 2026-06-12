# Research: sources/gcc/gcc/config/c6x/elf-common.h

## Purpose
This header defines ELF-wide driver and section conventions shared by the C6X bare-metal and uClinux target variants. It centralizes endian linker flags, assembler-driver option translation, and canonical section names for far and near data.

## Important APIs/Data Structures
The file is entirely macro-based. The key interfaces are `ENDIAN_LINK_SPEC`, `ASM_SPEC`, `DATA_SECTION_ASM_OP`, `READONLY_DATA_SECTION_ASM_OP`, `BSS_SECTION_ASM_OP`, `SDATA_SECTION_ASM_OP`, `SBSS_SECTION_ASM_OP`, and `TARGET_LIBGCC_SDATA_SECTION`. These macros are consumed by GCC’s driver and assembly output layers rather than by C++ code structures.

## Control Flow
Driver control flows through `ASM_SPEC`, which rewrites front-end options into assembler flags. It threads together `-march`, endianness, DSBT mode, PIC mode, and PID placement. Section control is simpler: the header names the default assembler directives for far data, const data, far BSS, near data, and small BSS so later code and generic ELF helpers place objects consistently.

## Dependencies
The spec strings depend on surrounding GCC driver macros such as `NO_FPIC2_SPEC`, `FPIC1_SPEC`, and `FPIC2_SPEC`. Runtime section selection in `c6x.cc` is expected to match the names declared here. OS-specific headers like `elf.h` and `uclinux-elf.h` include or build on these definitions.

## Integration Points
`config.gcc` injects this header into both `tic6x-*-elf` and `tic6x-*-uclinux` target header sets. The section names here align with `c6x_elf_select_section`, `c6x_select_rtx_section`, and related small-data decisions in `c6x.cc`. Linker and assembler command lines also inherit these spec strings directly.

## Risks
The main risk is string-spec brittleness: option-spec syntax is hard to read and easy to break. Another risk is drift between these textual section names and the explicit section-selection code in `c6x.cc`. A mismatch would not necessarily fail at compile time; it could surface as wrong section placement or linker warnings.

## Test/Build Signals
This header is pulled into every ELF-based C6X build via `config.gcc`. Its effects surface in emitted assembler directives and driver command lines, not in standalone tests. Regressions are most likely to appear as target assembler invocation changes, incorrect section names, or link-time layout issues.
