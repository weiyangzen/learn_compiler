# Research: sources/bpf-next/arch/arm/include/asm/vfpmacros.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/vfpmacros.h`
Purpose: assembler-only VFP load/store and sysreg helper macros. Key symbols/config: `VFPFMRX`, `VFPFMXR`, `VFPFLDMIA`, `VFPFSTMIA`, and logic for optional `d16-d31` handling depending on hwcaps/MVFR. Dependencies/integration: used by low-level VFP context-save assembly. Risks/study notes: mixed pre-v6/vfpv2/vfpv3 handling and hwcap probing make this easy to break if register counts change.
