# Research: sources/bpf-next/arch/powerpc/boot/addnote.c

Source group: `group-000808-0e8bc6874e65`
Grouped report: `Docs/researches/groups/group-000808-0e8bc6874e65_research.md`

## `sources/bpf-next/arch/powerpc/boot/addnote.c`
Host-side ELF post-processor used by the boot-wrapper flow. It opens an ELF image, detects 32/64-bit and endianness manually, finds spare space after existing program headers, adds two `PT_NOTE` program headers plus CHRP and IBM RPA note payloads, and rewrites `e_phnum`.

Dependencies are only libc/syscalls; no libelf is used. Integration role: make Open Firmware on RS/6000-class systems treat the image correctly by providing note program headers rather than sections. Risks/study points: it relies on fixed-size scratch buffer and preexisting zeroed slack space, so it is deliberately brittle outside expected boot image layouts.
