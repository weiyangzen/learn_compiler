# Research: sources/bpf-next/arch/alpha/include/asm/core_polaris.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/core_polaris.h`
Purpose: POLARIS controller address map and dense/BWX-only I/O backend for 21164PC systems. Key symbols: `POLARIS_*_BASE`, config-register aliases like `POLARIS_W_CMD`, `struct el_POLARIS_sysdata_mcheck`, `polaris_ioportmap/ioremap`. Depends on `asm/io_trivial.h`; role is a very simple dense-space implementation used by generic Alpha I/O wrappers. Risks/study: comments explicitly say only BWX/dense is supported, so sparse paths or non-BWX assumptions are intentionally absent.
