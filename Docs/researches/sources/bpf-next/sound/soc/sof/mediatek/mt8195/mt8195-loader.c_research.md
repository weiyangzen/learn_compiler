# Research: sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-loader.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mt8195/mt8195-loader.c`
- Purpose: MT8195 DSP boot/shutdown register sequence.
- Important symbols/configuration: `sof_hifixdsp_boot_sequence()` writes `DSP_ALTRESETVEC`, asserts `RUNSTALL`, selects alt reset vector, toggles `DRESET/BRESET`, enables PDebug, then releases stall; `sof_hifixdsp_shutdown()` reverses into stalled/reset state.
- Dependencies/integration: invoked by `mt8195_run()` and suspend/remove flow in `mt8195.c`.
- Risks: the sequence is hard-coded to this DSP block and assumes the vendor-prescribed 1us delay is sufficient.
- Study notes: compare with MT8186 loader code to see how SoC-specific reset logic varies under the same SOF boot model.
