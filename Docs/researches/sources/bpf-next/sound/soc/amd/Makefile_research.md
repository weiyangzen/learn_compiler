# Research: sources/bpf-next/sound/soc/amd/Makefile

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/Makefile`
Purpose: build mapping for the older AMD ACP/ASoC subtree plus handoff into generation-specific directories.

- Important symbols: standalone objects like `acp_audio_dma.o`, `snd-acp-config.o`, and machine drivers (`snd-soc-acp-*.o`); directory recursion for `raven/`, `renoir/`, `vangogh/`, `yc/`, `acp/`, `ps/`.
- Integration role: ties `sound/soc/amd/Kconfig` symbols to the older driver files in this manifest and to the newer ACP common subtree.
- Risks: two ACP frameworks coexist in one directory tree; module naming alone does not make architectural boundaries obvious.
- Study notes: if a config selects `SND_AMD_ACP_CONFIG`, both `acp/` and `snd-acp-config.o` are built.
