# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_ddi_buf_trans.h

Source group: `group-001651-5d5f7e0a0254`
Grouped report: `Docs/researches/groups/group-001651-5d5f7e0a0254_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_ddi_buf_trans.h`
- Purpose: shared type definitions for DDI buffer-translation entries across hardware generations.
- Important symbols/configuration: per-generation entry structs (`hsw_ddi_buf_trans`, `bxt_ddi_buf_trans`, `icl_ddi_buf_trans`, `icl_mg_phy_ddi_buf_trans`, `tgl_dkl_phy_ddi_buf_trans`, `dg2_snps_phy_buf_trans`, `xe3plpd_lt_phy_buf_trans`), tagged union `intel_ddi_buf_trans_entry`, container `intel_ddi_buf_trans`, and the API `intel_ddi_buf_trans_init()` plus `is_hobl_buf_trans()`.
- Dependencies: only needs Linux integer types plus forward declarations of encoder and CRTC state, so it acts as a compact schema for table data.
- Integration role: provides the ABI between the table-selection layer and the programming layer. `intel_ddi.c` reads different union members depending on the selected PHY programming path.
- Risks: the union-based design is compact but makes misuse easy; callers must know which member is valid from platform context. `hdmi_default_entry` is a plain `u8`, so selection bugs can become out-of-range bugs if table sizing and callers diverge.
- Study notes: this file is best read alongside the `encoder->set_signal_levels` implementations in `intel_ddi.c`, because each implementation explains how one union member maps onto actual MMIO fields.
