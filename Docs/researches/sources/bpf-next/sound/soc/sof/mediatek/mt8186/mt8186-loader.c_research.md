# Research: sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-loader.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-loader.c`
- Purpose: MT8186 DSP boot/shutdown register sequence.
- Important symbols/configuration: `mt8186_sof_hifixdsp_boot_sequence()` stalls the core, enables mailbox IRQs, sets alternate boot vector, toggles reset, then releases `RUNSTALL`; `mt8186_sof_hifixdsp_shutdown()` re-stalls and reasserts reset.
- Dependencies/integration: called by `mt8186_run()` and suspend/remove paths in `mt8186.c`; relies on register layout from `mt8186.h`.
- Risks: sequence is timing-sensitive and assumes a 1us reset delay is sufficient; there is no verification that the core actually starts.
- Study notes: this is the platform-specific reset/boot micro-sequence under the generic SOF boot flow.
