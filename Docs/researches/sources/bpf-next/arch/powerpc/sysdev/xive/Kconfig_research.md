# Research: sources/bpf-next/arch/powerpc/sysdev/xive/Kconfig

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xive/Kconfig`
- Purpose: Kconfig definitions for PowerPC XIVE interrupt support.
- Key symbols/config: base `PPC_XIVE` selects `PPC_SMP_MUXED_IPI` and `HARDIRQS_SW_RESEND`; `PPC_XIVE_NATIVE` depends on `PPC_POWERNV`; `PPC_XIVE_SPAPR` selects `PPC_XIVE`.
- Dependencies/integration/risks: pure config surface; separates native PowerNV and sPAPR implementations.
