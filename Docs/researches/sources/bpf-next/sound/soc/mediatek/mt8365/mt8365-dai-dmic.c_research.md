# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-dmic.c

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-dai-dmic.c`
- Purpose: backend DAI implementation for digital microphones, including per-channel-bank register selection, DMIC configuration, ADDA-assisted clocking, controls, and DAPM wiring.
- Important symbols/configuration: `struct mt8365_dmic_data` stores two-wire mode and clock phase settings; `get_chan_reg()` maps logical channel count ranges onto DMIC0-3 register banks. `mt8365_dai_configure_dmic()` builds `DMIC_TOP_CON_*` settings based on channel bank, wire mode, phase selection, and supported rates `8/16/32/48 kHz`.
- Startup/shutdown: enables main clock, ungates all four DMIC ADC top clocks, and turns on shared ADDA DMIC clock divider bits via `audio_dmic_adda_enable()`. Shutdown clears DMIC enable bits, disables ADDA DMIC clocking, waits 125 us for hardware timing, ungates all DMIC clocks, and disables main clock.
- Controls/widgets/routes: exports a simple `"DMIC IIR Switch"` and `"DMIC IIR Mode"` tied to `AFE_DMIC0_UL_SRC_CON0`, plus one `"DMIC"` capture DAI routed into interconnect inputs `I14`-`I21`.
- Device-tree integration: `init_dmic_priv_data()` reads `mediatek,dmic-mode`; if absent or false it defaults to separate-wire mode with phases CH1=`0`, CH2=`4`.
- Dependencies: uses clock helpers, common private state, and register macros from local headers plus ALSA core APIs.
- Integration role: provides the digital microphone source backend feeding the broader routing graph defined in the PCM core.
- Risks: the IIR switch/mode controls are hardwired to `AFE_DMIC0_UL_SRC_CON0`, while actual active channel banks may be DMIC1-3; visible controls may not fully reflect the selected bank. `mt8365_dai_configure_dmic()` uses `dai->symmetric_rate` and `dai->symmetric_channels` rather than the substream runtime parameters, which is unusual and means correctness depends on those fields being populated as expected by the framework. `irr_mode`/`dmic_mode` fields exist in the private struct but are not used here.
- Study notes: focus on the shared dependency on ADDA clocking and on how channel count selects the target DMIC bank. The DAI advertises up to 8 channels, but the register selection logic enables only one bank group based on the total requested channel count.
