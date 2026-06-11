# Research: sources/bpf-next/arch/powerpc/crypto/Makefile

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/crypto/Makefile`
Purpose: kbuild wiring for powerpc crypto objects and assembly generation. Key symbols/config: object lists for SPE/P10/VMX, `flavour` selection by endianness/ELF ABI, Perl rules generating `aesp10-ppc.S` and `ghashp10-ppc.S`, `OBJECT_FILES_NON_STANDARD_*`. Dependencies: kbuild and Perl generator scripts. Role: build-system glue connecting Kconfig selections to final objects and generated assembly. Risks/study: generated assembly flavor depends on ABI/endian configuration.
