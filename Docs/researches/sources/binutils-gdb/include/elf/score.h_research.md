# Research: sources/binutils-gdb/include/elf/score.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/score.h`
- Purpose: Score ELF ABI constants spanning instruction-parity markers, PIC/fixdep flags, processor-specific sections/dynamic tags, and relocations.
- Important config: `EF_SCORE_MACH`, `EF_SCORE_PIC`, `EF_SCORE_FIXDEP`, `GP_DISP_LABEL`, `SHF_SCORE_*`, and `DT_SCORE_*` show that this header covers both codegen model and dynamic-link metadata.
- Risks/study notes: The file interleaves ISA-format constants (`OPC_*`) with ELF ABI metadata, so it is partly an instruction-layout helper header. Section/dynamic tag definitions resemble MIPS-style GOT bookkeeping, implying specialized linker/runtime behavior.
