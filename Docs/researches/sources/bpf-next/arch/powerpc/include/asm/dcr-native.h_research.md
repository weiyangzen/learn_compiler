# Research: sources/bpf-next/arch/powerpc/include/asm/dcr-native.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/dcr-native.h`
Purpose: native Device Control Register accessors for PPC DCR-based SoCs, including direct and indirect register operations. It hides whether indexed DCR instructions are available.
Key symbols/config: `dcr_host_native_t`, `mfdcrx/mtdcrx`, `mfdcr/mtdcr` macros, fallback `__mfdcr/__mtdcr`, indirect helpers `__mfdcri/__mtdcri/__dcri_clrset`, `dcr_ind_lock`, `CPU_FTR_INDEXED_DCR`.
Integration/risk/study: Concurrency and CPU capability handling are the main concerns. The indirect accessors serialize through a global spinlock because they manipulate address/data register pairs.
