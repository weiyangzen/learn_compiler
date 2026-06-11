# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-audsys-clk.c

Source group: `group-004373-f45daba91a09`
Grouped report: `Docs/researches/groups/group-004373-f45daba91a09_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-audsys-clk.c`
- Purpose: registers the audsys local gate clocks as Linux `clk` objects so AFE code and DAPM clock supplies can request them by name.
- Important symbols/config:
  - `struct afe_gate`: compact description of each gate clock.
  - `GATE_AUD0...GATE_AUD6` macros: map clock IDs to `AUDIO_TOP_CON*` registers and bits.
  - `aud_clks[]`: complete clock inventory, including core AFE clocks, DMIC/ADDA clocks, memif gates, ETDM/I2S/TDM gates, and GASRC clocks.
  - `mt8195_audsys_clk_register()`: loops over `aud_clks[]`, calls `clk_register_gate()`, then publishes `clk_lookup` entries for `devm_clk_get()`/DAPM usage.
  - `mt8195_audsys_clk_unregister()`: unregisters gates and drops lookups.
- Dependencies:
  - Linux common clock framework.
  - `mt8195-audsys-clkid.h` enum ordering.
  - `mt8195-reg.h` for gate register offsets.
  - `afe->base_addr` and `afe_priv->lookup` from the core AFE object.
- Integration role: provides the named clock supplies used by other MT8195 files, especially DAPM widgets like `SND_SOC_DAPM_CLOCK_SUPPLY("aud_dac")`, `aud_pcmif`, `aud_hdmi_out`, memif clocks, and GASRC blocks.
- Risks:
  - Registration errors are logged and skipped, so later users may fail much later with missing clocks.
  - Mid-loop `-ENOMEM` on `clk_lookup` allocation returns immediately; previously registered clocks/lookups are not explicitly unwound until the devm action is installed at the end.
  - Clock names are ABI-like within the driver stack; renaming breaks DAPM supply lookup.
- Study notes:
  - Match `CLK_AUD_*` IDs here with `MT8195_CLK_AUD_*` consumers in other files.
  - The parent clock names (`top_a1sys_hp`, `top_apll*`, `top_audio_h`, etc.) show which domains each audio block depends on.
