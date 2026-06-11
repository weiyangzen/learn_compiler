# Research: sources/bpf-next/arch/sparc/crypto/Makefile

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/crypto/Makefile`
Purpose: wires SPARC crypto objects into Kbuild. Important symbols/config: `aes-sparc64-y := aes_glue.o`, `camellia-sparc64-y := camellia_asm.o camellia_glue.o`. Dependencies: matching Kconfig symbols. Integration role: builds each accelerated algorithm as a multi-object module/obj. Risks/study notes: AES is pure C glue to external assembly/helper symbols, while Camellia explicitly includes assembly in this directory.
