# Research: sources/bpf-next/include/linux/platform_data/x86/clk-pmc-atom.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/clk-pmc-atom.h`
Purpose: Intel BayTrail/CherryTrail PMC platform clock configuration. Key symbols: `struct pmc_clk` and `struct pmc_clk_data { base, *clks, critical }`. Integration role is describing PMC-controlled clocks, frequencies, parents, MMIO base, and whether firmware-enabled clocks must stay critical. Risks/study: supported frequencies are restricted by comments.
