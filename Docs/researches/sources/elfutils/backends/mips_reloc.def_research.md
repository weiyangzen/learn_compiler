# Research: sources/elfutils/backends/mips_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/mips_reloc.def`
Purpose: relocation manifest for MIPS. Important config: covers classic MIPS relocs, GOT/CALL/HI16/LO16 families, TLS, PC-relative compact forms, and GNU extensions; many are `REL`-only, with some runtime `DYN` TLS entries. Integration role: feeds generated relocation logic, with special relevance because MIPS64 may pack multiple relocation types into one word. Risk/study note: policy is architecture-specific and looser for some runtime-looking relocs like `COPY`/`JUMP_SLOT`, both tagged `REL` here.
