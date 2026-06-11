# Research: sources/bpf-next/arch/powerpc/platforms/85xx/corenet_generic.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/85xx/corenet_generic.c`
- Purpose/role: generic machine support for a wide range of CoreNet boards and hypervisor variants.
- Key symbols/deps: `corenet_generic_probe()`, `boards[]`, hypervisor `-hv` compatibility synthesis, `corenet_gen_pic_init()`, `corenet_gen_setup_arch()`, `of_platform_bus_probe()`, `ehv_pic_*`, `fsl_hv_*`.
- Risks/study notes: probe logic is DT-compatibility driven and also mutates `ppc_md` behavior for Freescale hypervisor guests; IRQ backend and timebase-sync behavior diverge materially in HV mode.
