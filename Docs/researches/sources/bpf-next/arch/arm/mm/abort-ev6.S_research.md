# Research: sources/bpf-next/arch/arm/mm/abort-ev6.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/abort-ev6.S`
`v6_early_abort` mostly reads FSR/FAR and forwards to `do_DataAbort`, but conditionally contains `CONFIG_ARM_ERRATA_326103` logic to repair missing write indication for faulty `SWP` on ARM1136 by decoding the faulting ARM instruction. Key symbols are `CONFIG_ARM_ERRATA_326103`, `PSR_J_BIT`, `PSR_T_BIT`, `ARM_BE8(rev ...)`, and `teq_ldrd`. Integration role is the ARMv6 early-abort backend with silicon-specific fixup. Risk/study note: the erratum path is CPU-ID-specific and ARM-mode-only; wrong CPU matching or endian assumptions would corrupt abort classification.
