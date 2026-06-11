# Research: sources/bpf-next/arch/powerpc/sysdev/cpm_common.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/cpm_common.c`
Provides common CPM init, optional CPM early-debug UART output, and GPIO-chip support for CPM2/8xx style ports. The major visible integration points are `cpm_init()`, `udbg_init_cpm()`, and `cpm2_gpiochip_add32()`; risks are early-debug fixed mappings and the shadowed GPIO data register (`cpdata`) needing to stay coherent with hardware state.
