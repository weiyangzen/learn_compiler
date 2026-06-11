# Research: sources/bpf-next/arch/nios2/boot/compressed/Makefile

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/boot/compressed/Makefile`
- Purpose/integration: links the self-decompressing Nios II boot stub plus compressed payload.
- Key symbols/deps: objects `head.o misc.o piggy.o`, custom linker flags, `piggy.o` built from raw gzip data with `ld --format binary --oformat elf32-littlenios2`, and final compressed `vmlinux`.
- Study notes: `vmlinux.scr` is an implicit dependency from elsewhere; this Makefile just assembles the decompressor image.
