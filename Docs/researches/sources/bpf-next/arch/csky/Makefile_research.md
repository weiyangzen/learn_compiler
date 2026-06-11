# Research: sources/bpf-next/arch/csky/Makefile

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/Makefile`
- Purpose: top-level csky build rules and arch-specific compiler/linker flags.
- Key symbols/config: derives `CPUTYPE`, `CSKYABI`, optional `FPUEXT/VDSPEXT/TEEEXT`; sets `-mcpu`, assembler CPU string, endian flags, `-mno-stack-size` for ABI v2, includes ABI-specific headers, defines boot image targets.
- Dependencies/integration: selects `arch/csky/abiv1/` or `abiv2/` as `core-y`, adds arch libgcc, controls produced `zImage/Image/uImage`.
- Risks: flag composition must match selected CPU/ABI exactly; assembler and compiler CPU strings diverge intentionally.
- Study notes: central point for understanding why `abi/` headers resolve differently across builds.
