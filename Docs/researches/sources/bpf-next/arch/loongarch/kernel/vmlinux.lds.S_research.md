# Research: sources/bpf-next/arch/loongarch/kernel/vmlinux.lds.S

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kernel/vmlinux.lds.S`
- Linker script for the LoongArch kernel image, including PE/COFF alignment for EFI, section layout, relocation tables, and ORC unwind table placement.
- Important configuration branches: `CONFIG_32BIT` changes `PHYSADDR_MASK`; `CONFIG_SMP` adds `PERCPU_SECTION`; `CONFIG_RELR`, `CONFIG_RELOCATABLE`, and `CONFIG_EFI_STUB` add specialized sections/symbols.
- The script places text/init/data/BSS with large `PECOFF_SEGMENT_ALIGN`, defines `_text/_stext/_etext`, init boundaries, and emits `.altinstructions`, `.rela.dyn`, `.relr.dyn`, `.la_abs`, `ORC_UNWIND_TABLE`, and debug sections.
- `BSS_FIRST_SECTIONS` forces `.bss..swapper_pg_dir` to the start of `.bss` for 64K alignment, which is architecture/MMU relevant.
- Study note: unwind, relocation, EFI, and page-table assumptions all depend on exact section ordering here.
