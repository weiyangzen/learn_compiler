# Research: sources/bpf-next/arch/arm/mach-omap2/sdrc.c

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/sdrc.c`
- Purpose: common OMAP2/3 SDRC/SMS initialization and minimal context-save support.
- Important symbols: global bases `omap2_sdrc_base` / `omap2_sms_base`, `omap2_set_globals_sdrc()`, `omap2_sdrc_init()`, and `omap2_sms_restore_context()`.
- Dependencies/integration: uses inline register helpers from `sdrc.h`; stores `sdrc_init_params_cs0/cs1` for later SDRC timing use elsewhere.
- Risks/study notes: init deliberately avoids setting `PWDENA` due to documented OMAP34xx erratum memory corruption. Only SMS context is saved here, not full SDRC state.
