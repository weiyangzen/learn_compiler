# Research: sources/bpf-next/arch/arm/mach-omap2/omap-headsmp.S

Source group: `group-000703-4e8c2b48a664`
Grouped report: `Docs/researches/groups/group-000703-4e8c2b48a664_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap-headsmp.S`
- Purpose: assembly entry points for secondary CPU bring-up on OMAP4/4460/5, including HYP-mode path.
- Important symbols: `omap_secondary_startup`, `omap4_secondary_startup`, `omap4460_secondary_startup`, `omap5_secondary_startup`, `omap5_secondary_hyp_startup`, `AUX_CORE_BOOT0_PA`, `API_HYP_ENTRY`.
- Dependencies: ROM/SMC ABI, physical AuxCoreBoot0 register semantics, generic ARM `secondary_startup`.
- Integration role: ROM or primary CPU jumps here to park/release secondaries until Linux startup address and CPU-ID match conditions are satisfied.
- Risks: hard-coded SMC function IDs and bit shifts are silicon/ROM-contract sensitive; 4460 path manually re-enables GIC distributor for ROM erratum workaround.
