# Research: sources/bpf-next/sound/soc/ti/omap3pandora.c

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/ti/omap3pandora.c`
Pandora handheld machine driver with two links: PCM1773 output via McBSP2 and TWL4030 input via McBSP4. Key behavior is board power sequencing: `omap3pandora_dac_event()` enforces regulator/GPIO timing from the DAC datasheet, `omap3pandora_hp_event()` toggles the amp GPIO, and `hw_params` sets codec sysclk plus external McBSP clock/divider from sample rate. Dependencies are machine-type detection, McBSP sysclk/divider API, GPIOs `dac`/`amp`, regulator `"vcc"`, and old `soc-audio` platform-device registration. Risks: global static state, legacy non-DT registration path only, and hardcoded divider/sysclk assumptions. Study notes: output and input use separate links because playback bypasses TWL4030 DAC while capture still uses TWL4030 analog inputs.
