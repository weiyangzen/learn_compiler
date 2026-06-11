# Research: sources/bpf-next/arch/s390/tools/relocs.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/tools/relocs.c`
Host-side ELF parser that extracts relocation offsets from s390 `vmlinux` and emits `.vmlinux.relocs_64`. Key stages are ELF header/section parsing with endian conversion, relocation table loading, filtering in `do_reloc()`, offset collection/sorting, and assembler-text emission; dependencies are libc ELF definitions and s390 relocation type knowledge. Integration role is relocation metadata generation for the boot image; risks are strict support for only a subset of relocation types and fatal exits on unexpected ELF layout. Study note: only `R_390_64` is emitted, while many PC-relative/GOT forms are ignored.
