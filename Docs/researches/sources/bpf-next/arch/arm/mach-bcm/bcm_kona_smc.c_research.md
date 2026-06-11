# Research: sources/bpf-next/arch/arm/mach-bcm/bcm_kona_smc.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-bcm/bcm_kona_smc.c`
- Purpose and role: secure monitor call transport for Broadcom Kona mobile SoCs.
- Key symbols/config: `bcm_kona_smc_init()` maps the DT-declared bounce buffer, `bcm_kona_do_smc()` issues `smc #0`, `__bcm_kona_smc()` marshals args in CPU0 context, and public `bcm_kona_smc()` forwards via `smp_call_function_single(0, ...)`.
- Dependencies, risks, study notes: secure monitor can only run on CPU0, so SMP forwarding is mandatory. Buffer mapping and cache flushing are central; failures here affect L2 enablement and any future secure services using the same path.
