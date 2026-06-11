# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.h

Source group: `group-001667-7de8329cb638`
Grouped report: `Docs/researches/groups/group-001667-7de8329cb638_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_snps_hdmi_pll.h`
- Purpose: declaration header for runtime Synopsys HDMI PLL calculators.
- Important symbols/configuration:
  - `intel_snps_hdmi_pll_compute_mpllb()`
  - `intel_snps_hdmi_pll_compute_c10pll()`
- Dependencies: `linux/types.h` plus forward declarations of `intel_mpllb_state` and `intel_c10pll_state`.
- Integration role: lets other SNPS PHY code request calculated HDMI PLL states without exposing algorithm internals.
- Risks:
  - Very small API surface; correctness depends entirely on callers providing the expected pixel-clock units and destination state types.
- Study notes:
  - This header marks the algorithmic path as separate from the static-table path in `intel_snps_phy.c`.
