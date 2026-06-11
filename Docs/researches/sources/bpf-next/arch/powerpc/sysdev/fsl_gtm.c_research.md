# Research: sources/bpf-next/arch/powerpc/sysdev/fsl_gtm.c

Source group: `group-000852-435eea665e64`
Grouped report: `Docs/researches/groups/group-000852-435eea665e64_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/fsl_gtm.c`
Implements a shared Freescale GTM timer allocator and 16-bit timer API over OF-discovered timer blocks. Key entry points are `gtm_get_timer16()`, `gtm_set_timer16()`, `gtm_set_exact_timer16()`, `gtm_stop_timer16()`, and `fsl_gtm_init()`; study prescaler math and the CPM2-vs-non-CPM2 register differences.
