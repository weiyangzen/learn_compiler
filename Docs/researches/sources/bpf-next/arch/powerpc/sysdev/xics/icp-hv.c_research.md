# Research: sources/bpf-next/arch/powerpc/sysdev/xics/icp-hv.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/icp-hv.c`
- Purpose: hypervisor-call-based ICP backend for XICS on pSeries/LPAR environments.
- Key symbols/config: wrappers around `H_XIRR`, `H_CPPR`, `H_EOI`, `H_IPI`; `icp_hv_get_irq()`, `icp_hv_eoi()`, priority/IPI helpers, and `icp_hv_ops`.
- Dependencies/integration/risks: depends on PAPR hypercalls, `xics_host`, and shared XICS CPPR stack helpers; failures are mostly logged/WARNed, and unknown vectors are delegated to common XICS masking logic.
