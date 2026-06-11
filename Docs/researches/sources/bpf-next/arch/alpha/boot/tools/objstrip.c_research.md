# Research: sources/bpf-next/arch/alpha/boot/tools/objstrip.c

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/boot/tools/objstrip.c`
- Purpose: host utility to extract raw bootable payloads from ELF or ECOFF executables and optionally create primary SRM bootblocks.
- Important symbols/config: modes `-v`, `-b`, `-p`; ELF path via `elfhdr`/`elf_phdr`; ECOFF/a.out path via `struct exec`; `BLOCK_SIZE=512`.
- Dependencies: host headers plus Linux object-format headers (`linux/a.out.h`, `linux/coff.h`, `linux/elf.h`); build assumes Alpha target objects.
- Integration role: converts linked boot stubs and kernel images into flat binaries consumed by `arch/alpha/boot/Makefile` for final image concatenation.
- Risks: assumes OMAGIC/one-program-header style layout and warns “forgot to link with -N?”; format parsing is strict and binary-layout dependent. In `-p` mode it emits a bootblock describing size in sectors.
- Study notes: this is an ABI-critical tool for Alpha boot image construction; linker flags in the boot makefile are chosen to satisfy its assumptions.
