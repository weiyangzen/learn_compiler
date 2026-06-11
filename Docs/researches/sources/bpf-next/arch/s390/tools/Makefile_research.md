# Research: sources/bpf-next/arch/s390/tools/Makefile

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/tools/Makefile`
Builds s390-specific host tools and generated headers. It defines `gen_facilities`, `gen_opcode_table`, and `relocs`, and wires generated outputs into `arch/$(ARCH)/include/generated/asm/{facility-defs,dis-defs}.h`; dependencies are host compiler, `opcodes.txt`, and standard Kbuild filechk patterns. Integration role is build-time generation of ABI/decoder metadata used elsewhere in the arch code.
