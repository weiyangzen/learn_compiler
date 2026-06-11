# Research: sources/bpf-next/arch/powerpc/sysdev/xics/Kconfig

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/xics/Kconfig`
- Purpose: Kconfig definitions for XICS interrupt-controller support and its ICP/ICS backend variants.
- Key symbols/config: `PPC_XICS` selects `PPC_SMP_MUXED_IPI` and `HARDIRQS_SW_RESEND`; backend bools `PPC_ICP_NATIVE`, `PPC_ICP_HV`, `PPC_ICS_RTAS`, `PPC_ICS_NATIVE`.
- Dependencies/integration/risks: all options default `n`; backend selection is compile-time and mirrors the split visible in `xics-common.c`.
