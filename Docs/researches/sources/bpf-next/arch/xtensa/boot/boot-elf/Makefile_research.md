# Research: sources/bpf-next/arch/xtensa/boot/boot-elf/Makefile

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/boot/boot-elf/Makefile`
Purpose: builds ELF boot image with a reset vector wrapper around raw kernel binary.
Key pieces: `bootstrap.o` plus synthetic `Image.o` with an added `image` section; links final `Image.elf` using `boot.lds`.
Integration/risk/study: objcopy section injection and linker script layout are the key ABI/tooling points.
