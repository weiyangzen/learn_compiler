# Research: sources/bpf-next/drivers/clk/meson/g12a-aoclk.c

Source group: `group-001113-ee3d73e50486`
Grouped report: `Docs/researches/groups/group-001113-ee3d73e50486_research.md`

## `sources/bpf-next/drivers/clk/meson/g12a-aoclk.c`
- Purpose: defines the G12A always-on clock controller and reset mapping for the AO domain, exposed via `meson_aoclkc_probe` and `compatible = "amlogic,meson-g12a-aoclkc"`.
- Important symbols/config: AO register offsets; AO peripheral gate macros `G12A_AO_PCLK`; dual-divider based 32K and CEC subtrees; RTC source mux `g12a_ao_cts_rtc_oscin`; AO SAR ADC mux/div/gate; reset bit array `g12a_ao_reset`; published clock table `g12a_ao_hw_clks`.
- Dependencies: `meson-aoclk.h`, `clk-regmap.h`, `clk-dualdiv.h`, DT clock/reset bindings for G12A AO.
- Integration role: provides the always-on companion clock provider distinct from the main EE domain controller in `g12a.c`, including both clocks and resets.
- Risks: many AO gates are marked `CLK_IGNORE_UNUSED` “for historic reasons,” which the comments explicitly question. The 32K and CEC clock generation logic depends on the same hard-coded dual-divider table used for low-power timing accuracy.
- Study notes: this file is a compact example of how the shared dual-divider machinery gets embedded into a SoC controller. It also shows how Meson AO drivers bundle reset-controller metadata alongside clock metadata.
