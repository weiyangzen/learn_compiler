# Research: sources/bpf-next/drivers/memory/tegra/tegra264.c

Source group: `group-002277-bbf4fdccc7d7`
Grouped report: `Docs/researches/groups/group-002277-bbf4fdccc7d7_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra264.c`
- Purpose: Tegra264 MC SoC description with BPMP ICC support and substantially expanded interrupt/fault decoding for MCF/HUB/HUBC/SBS/channel error blocks.
- Important symbols: `tegra264_mc_clients[]` maps visible MC clients to BPMP bandwidth classes; `tegra264_mc_icc_set()` mirrors Tegra234’s BPMP bandwidth request flow; `mcf_log_fault()` and `hub_log_fault()` decode interrupt bits into client/address/error descriptions; `handle_*_irq()` functions partition interrupts by fabric block; `tegra264_mc_regs`, `tegra264_mc_intmasks[]`, and `tegra264_mc_soc` define the platform contract.
- Dependencies: DT bindings, Tegra ICC, BPMP, generic MC core, and many register/bit macros from `mc.h`/other included Tegra headers.
- Integration role: this is both a static descriptor and the platform-specific IRQ frontend for a newer, multi-block MC fabric. Generic MC code uses the exported `tegra264_mc_soc`, but interrupt handling is largely specialized here.
- Risks: fault decoding walks `mc->soc->clients` linearly for every interrupt; error description arrays are sparse and can yield NULL/`unknown`; `handle_hub_irq()` trusts hub index bits from hardware and maps them through `mc_hubc_aperture_number`; incorrect mask/register pairing would misclear or misreport errors.
- Study notes: compare with Tegra234 to see the jump in in-kernel error visibility; this file is the best reference for Tegra264 MC interrupt topology and status-register semantics.
