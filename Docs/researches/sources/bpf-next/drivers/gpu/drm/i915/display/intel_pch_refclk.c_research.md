# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_refclk.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_refclk.c`
- Purpose: reference-clock setup for split-PCH platforms, especially SSC/iCLKIP/CLKOUT_DP and LPT SBI-mediated programming.
- Important symbols: `intel_init_pch_refclk()`, `lpt_program_iclkip()`, `lpt_get_iclkip()`, `lpt_disable_clkout_dp()`, `ilk_init_pch_refclk()`, `lpt_init_pch_refclk()`, plus LPT mPHY/clock-bending helpers.
- Dependencies: SBI read/write/lock API, south-display MMIO registers, panel SSC policy from `intel_panel_use_ssc()`, DPLL state inspection, per-platform PCH macros.
- Integration role: programs reference clocks used by PCH display blocks and certain panel/FDI paths, while preserving BIOS-selected SSC sources when already in use by active PLLs.
- Risks: hardware sequencing is delay-sensitive (`udelay()`-based) and documented as workaround-heavy; comments admit runtime clock hierarchy is incomplete, so some references stay enabled conservatively; wrong SSC decisions can destabilize display links.
- Study notes: LPT uses SBI-side programmable clocks; ILK/CPT use `PCH_DREF_CONTROL` source selection. The code distinguishes “panel present,” “CPU eDP present,” and “PLL already using SSC.”
