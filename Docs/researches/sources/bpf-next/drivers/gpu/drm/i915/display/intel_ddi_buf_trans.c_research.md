# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_ddi_buf_trans.c

Source group: `group-001651-5d5f7e0a0254`
Grouped report: `Docs/researches/groups/group-001651-5d5f7e0a0254_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_ddi_buf_trans.c`
- Purpose: contains the platform-specific DDI voltage swing / pre-emphasis translation tables and the selector logic that chooses the right table for a given encoder, output type, PHY, and link rate.
- Important symbols/configuration: the file is dominated by static `struct intel_ddi_buf_trans` tables for HSW through Xe3. Runtime selection happens through helpers like `hsw_get_buf_trans()`, `icl_get_combo_buf_trans()`, `tgl_get_dkl_buf_trans()`, `mtl_get_c20_buf_trans()`, and the dispatcher `intel_ddi_buf_trans_init()`. Feature toggles `use_edp_hobl()` and `use_edp_low_vswing()` steer eDP-specific table choice.
- Dependencies: relies on `intel_ddi_buf_trans.h` for entry layouts, `intel_ddi.h`/`intel_dp.h` for encoder and DP state, and platform predicates from `intel_display_utils.h`. It is consumed by `intel_ddi.c` through `encoder->get_buf_trans()`.
- Integration role: isolates analog/PHY tuning data from the main DDI sequencing code. `intel_ddi_level()` in `intel_ddi.c` computes an index; this file decides what that index means on each platform and for DP/HDMI/eDP/FDI/UHBR cases.
- Risks: correctness depends on selecting the exact table variant for platform, PHY type, output type, and link rate. Wrong table selection can silently misprogram signal integrity. There is also subtle port-specific truncation on Skylake (`skl_buf_trans_num_entries()`), and HOBL/low-vswing logic depends on connector VBT state and runtime failure state.
- Study notes: ignore raw numeric contents on first pass. Focus first on selector structure and branching dimensions: platform family, combo vs DKL/MG/SNPS/LT PHY, HDMI vs DP vs eDP, low-vswing/HOBL, and HBR/HBR2/HBR3/UHBR thresholds.
