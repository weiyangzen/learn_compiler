# Research: sources/binutils-gdb/bfd/libpei.h

Source group: `group-000140-afe64ddafadb`
Grouped report: `Docs/researches/groups/group-000140-afe64ddafadb_research.md`

## `sources/binutils-gdb/bfd/libpei.h`
- Private PE/PEI support header for the generic COFF-based Windows executable/image backend. It mostly defines field access macros, architecture-selection macro aliases, and shared PE/PEI function prototypes implemented elsewhere.
- Important symbols/configuration: families of `GET_*`/`PUT_*` macros abstract endian/width differences for file headers, aux entries, line numbers, optional headers, and section headers. Compile-time target switches (`COFF_WITH_pex64`, `COFF_WITH_pep`, `COFF_WITH_peAArch64`, `COFF_WITH_peLoongArch64`, `COFF_WITH_peRiscV64`, default 32-bit PE) select 32-bit vs 64-bit optional-header fields and rename generic helper symbols (`_bfd_XX*`, `_bfd_XXi*`) to target-specific implementations.
- Integration role: this header is the portability/configuration shim between generic COFF code and concrete PE-family backends. It normalizes symbol swapping, aux swapping, optional-header handling, CodeView debug record processing, and pdata printing across PE32, PE32+, and multiple architectures.
- Dependencies: `hidden.h`, COFF field-access macros like `H_GET_16/32/64` and `H_PUT_*`, COFF/PE structs such as `CODEVIEW_INFO`, and the COFF linker type `struct coff_final_link_info`.
- Risks: behavior is heavily compile-time selected, so build configuration directly changes ABI handling; field-width macros must match the target format exactly or headers/debug info become corrupt; symbol aliasing via `_bfd_XX*` makes static tracing harder and can hide architecture-specific differences.
- Study notes: first determine which `COFF_WITH_*` branch is active for a given build. After that, this file becomes a simple mapping table from generic PE operations to the correct implementation family.
