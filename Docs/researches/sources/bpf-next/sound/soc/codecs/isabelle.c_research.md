# Research: sources/bpf-next/sound/soc/codecs/isabelle.c

Source group: `group-004288-e21ad405429a`
Grouped report: `Docs/researches/groups/group-004288-e21ad405429a_research.md`

## `sources/bpf-next/sound/soc/codecs/isabelle.c`
- **Purpose:** Large TI “Isabelle” low-power codec driver exposing a very rich analog/digital routing graph over I2C/regmap.
- **Important symbols/config:** `isabelle_reg_defs[]` seeds regmap defaults. The file is dominated by ASoC enums/controls for RX/TX source muxes, sidetone routing, analog mic selection, mixer switches, and many TLV volume controls. `isabelle_dapm_widgets[]` and `isabelle_intercon[]` define the main topology: two DAIs in, two DAIs out, multiple DL/RX/DPGA/DAC paths, sidetone paths, AMIC/DMIC capture paths, and multiple analog output drivers.
- **Dependencies:** Depends heavily on register constants from `isabelle.h`, plus regmap/I2C and ALSA SoC DAPM. No DT/OF matching is present in the visible code; binding is via I2C device ID.
- **Integration role:** Registers four DAIs: three playback-facing (`isabelle-dl1`, `isabelle-dl2`, `isabelle-lineout`) and one capture (`isabelle-ul`). `isabelle_hw_params()` only supports 20-bit or 32-bit samples and sample rates 8-48 kHz. `isabelle_set_dai_fmt()` supports master/slave plus I2S/left-justified/PDM.
- **Risks:** The route/control matrix is large and string-driven; machine-driver naming mismatches will silently break paths. The filter/bypass control set is dense and easy to misread. The file includes interrupt/status register definitions indirectly through the header, but this visible implementation does not use them for jack or fault handling.
- **Study notes:** Best read as three layers: reg defaults, control/mux declarations, then the DAPM graph. `isabelle_hs_mute()`, `isabelle_hf_mute()`, and `isabelle_line_mute()` show how per-playback DAI semantics map onto different DAC soft-ramp registers.
