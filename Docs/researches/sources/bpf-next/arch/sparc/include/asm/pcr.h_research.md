# Research: sources/bpf-next/arch/sparc/include/asm/pcr.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pcr.h`
Purpose: abstract access to performance control/counter registers across SPARC CPU variants. `struct pcr_ops` supplies function pointers plus NMI enable/disable bit patterns; the header also defines Niagara-family PCR bitfields and deferred PCR work helpers. Integration is with perf/NMI overflow handling and CPU-specific backends via the global `pcr_ops`; risk is that bit layouts differ by CPU family, so using `PCR_N2_*` vs `PCR_N4_*` incorrectly would corrupt PMU programming.
