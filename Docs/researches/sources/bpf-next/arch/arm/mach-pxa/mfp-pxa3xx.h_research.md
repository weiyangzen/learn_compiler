# Research: sources/bpf-next/arch/arm/mach-pxa/mfp-pxa3xx.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/mfp-pxa3xx.h`
Purpose: shared PXA3xx MFP front-end and default GPIO macro table. Key symbols/config: `MFPR_BASE`, hundreds of `GPIO*_GPIO` defaults, and thin wrappers `pxa3xx_mfp_read()`, `pxa3xx_mfp_write()`, `pxa3xx_mfp_config()` over the generic `mfp` core. Dependencies/integration: family-specific macro headers (`mfp-pxa300.h`, `mfp-pxa320.h`) build on this base; SoC init code supplies MFPR address maps. Risks/study notes: this layer is intentionally thin; real behavior comes from the generic `linux/soc/pxa/mfp.h` implementation and SoC-specific address-map setup.
