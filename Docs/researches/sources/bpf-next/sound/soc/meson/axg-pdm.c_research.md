# Research: sources/bpf-next/sound/soc/meson/axg-pdm.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-pdm.c`
- Purpose: AXG PDM capture DAI with programmable HCIC/LPF/HPF filter chain, dclk/sysclk management, and sample-pointer timing setup.
- Important symbols: `struct axg_pdm_filters` and baked-in default taps/config; `axg_pdm_set_lpf_filters()` streams coefficients into coefficient RAM; `axg_pdm_hw_params()` derives oversampling, clocks, and enabled channels.
- Dependencies/integration: Standalone regmap-based capture component; depends on three clocks (`pclk`, `dclk`, `sysclk`) and uses DT match data for platform filter config.
- Risks/study notes: Filter coefficients are hard-coded “sane defaults”; the comment explicitly says firmware/configurable alternatives may be needed later. Sample-pointer math depends on `sysclk` not exceeding a limit relative to `dclk`; overflow is guarded but only after clocks are programmed.
