# Research: sources/bpf-next/arch/powerpc/include/asm/disassemble.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/disassemble.h`
Purpose: instruction field extractors and DSISR construction helpers for PowerPC instruction words. It is utility code for disassembly/emulation/fault analysis.
Key symbols/config: `get_op/xop/sprn/dcrn/tmrn/rt/ra/rb/...`, `IS_XFORM`, `IS_DSFORM`, `make_dsisr()`.
Integration/risk/study: `make_dsisr()` encodes architected mappings from instruction bits to DSISR bits; that mapping is easy to get wrong and is the key logic here.
