# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/pgtable.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/pgtable.h`
Purpose: top-level Book3S page-table include switch between 32-bit and 64-bit implementations. No local logic.
Key symbols/config: `CONFIG_PPC64` selects `asm/book3s/64/pgtable.h` or `32/pgtable.h`.
Integration/risk/study: Serves as stable include path for common code. All meaning is delegated to the selected backend.
