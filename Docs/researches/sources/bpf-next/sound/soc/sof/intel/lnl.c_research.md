# Research: sources/bpf-next/sound/soc/sof/intel/lnl.c

Source group: `group-004389-b341f3f49918`
Grouped report: `Docs/researches/groups/group-004389-b341f3f49918_research.md`

## `sources/bpf-next/sound/soc/sof/intel/lnl.c`
- Purpose/Integration: Lunar Lake specialization on top of Meteor Lake-style ACE IPC4 support, mainly enabling HDA multi-link offload for DMIC/SSP alternate links and switching SoundWire IRQ/wake handling to extended-link logic.
- Key symbols/deps/risks/study notes: `hdac_bus_offload_dmic_ssp()` toggles EML offload on Intel SSP/DMIC links; probe/resume/runtime-resume wrappers call generic HDA routines then re-enable offload; `lnl_dsp_check_sdw_irq()` uses `hdac_bus_eml_check_interrupt()`, and `lnl_sdw_check_wakeen_irq()` interprets global HDA `STATESTS`. Risks: offload enablement is treated as required post-probe/resume state, so failures can degrade DMIC/SSP setup; ACE2+ assumptions are baked into `lnl_chip_info`.
