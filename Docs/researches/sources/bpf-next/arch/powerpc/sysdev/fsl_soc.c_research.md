# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_soc.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_soc.c`
- Purpose: generic Freescale SoC helpers for IMMR base lookup, system/bus/BRG/baud frequency discovery, reset control registration, DIU ops export, and hypervisor restart/halt hooks.
- Key symbols/config: cached globals `immrbase`, `sysfreq`, `brgfreq`, `fs_baudrate`; DT lookups via `of_find_node_by_type/compatible`; `setup_rstcr()` gated by `CONFIG_FSL_SOC_BOOKE || CONFIG_PPC_86xx`; `fsl_hv_restart()`/`fsl_hv_halt()` gated by `CONFIG_EPAPR_PARAVIRT`.
- Dependencies/integration/risks: integrates platform code with DT and restart notifier infrastructure; relies on hardcoded node names/properties and a fixed `rstcr` offset (`+ 0xb0`); cache-once helpers never refresh if firmware data changes.
