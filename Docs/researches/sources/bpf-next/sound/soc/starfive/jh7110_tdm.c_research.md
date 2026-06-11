# Research: sources/bpf-next/sound/soc/starfive/jh7110_tdm.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/starfive/jh7110_tdm.c`
- Purpose: JH7110 TDM CPU DAI for playback and capture with generic DMAengine PCM. Important symbols are the PCM control register macros, `struct tdm_chan_cfg`, `jh7110_tdm_syncdiv()`, `jh7110_tdm_config()`, and the DAI ops for format, params, and trigger.
- Dependencies/integration: matched by `"starfive,jh7110-tdm"`, depends on six clocks plus reset array, and registers both the DAI and a compatible DMAengine PCM instance. DMA addresses are pre-filled with the hard-coded FIFO physical address.
- Risks/study notes: `set_dai_fmt()` only handles master/slave selection and does not expose broader format/inversion control; the FIFO address is a fixed constant instead of a resource-relative offset; `system_resume()` restores registers before `pm_runtime_force_resume()`, so MMIO writes may occur while clocks are still gated.
