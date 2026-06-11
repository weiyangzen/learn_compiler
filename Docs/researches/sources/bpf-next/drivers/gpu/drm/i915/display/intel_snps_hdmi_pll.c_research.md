# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.c

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.c`
- Purpose: computes Synopsys PHY HDMI PLL programming at runtime when a precomputed MPLLB table is unavailable or when a C10 PLL state is needed.
- Important symbols/configuration:
  - Internal result carrier: `struct pll_output_params`.
  - Math helpers: `interp()` and `get_ana_cp_int_prop()`.
  - Main algorithm: `compute_hdmi_tmds_pll()`.
  - Public entry points: `intel_snps_hdmi_pll_compute_mpllb()` and `intel_snps_hdmi_pll_compute_c10pll()`.
  - Platform-specific calibration data is embedded as curve tables for DG2 and C10 (`curve_freq_hz`, `curve_0/1/2`).
- Dependencies: Linux math helpers (`int_sqrt`, rounding/division macros), register field macros from SNPS/C10 PHY headers, and display state structs.
- Integration role: supplies synthesized PLL register values for HDMI modes, complementing the large static tables in `intel_snps_phy.c`.
- Risks:
  - Algorithm depends on dense hardware-tuned constants and scaling factors (`CURVE*_MULTIPLIER`, hardcoded reference clocks, curve tables); correctness is hard to validate by inspection.
  - Mixed-width arithmetic, repeated manual scaling, and use of `do_div` make overflow/precision mistakes plausible if future ranges change.
  - Inputs like `ref_range`, `ana_cp_*_gs`, and `prescaler_divider` are passed through but only used as hardware-specific constants.
- Study notes:
  - `pixel_clock` is converted into TMDS/data-rate space, then into VCO, divider, fractional-N, and charge-pump settings.
  - The two public functions share one algorithm but map results into different register layouts (`intel_mpllb_state` vs `intel_c10pll_state`).
