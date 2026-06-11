# Research: sources/bpf-next/sound/soc/dwc/Makefile

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/dwc/Makefile`
Purpose: Build rules for the DesignWare ASoC directory.

Important symbols/configuration: `designware_i2s.o` is a composite object built from `dwc-i2s.o`, with `dwc-pcm.o` conditionally added when `CONFIG_SND_DESIGNWARE_PCM` is enabled.

Dependencies/integration: Mirrors the Kconfig split between core controller logic and optional PIO PCM shim. Exported module name is `designware_i2s.o`, not one object per source file.

Risks: None in isolation; the interesting behavior is that PIO support is linked into the same final module, so runtime path selection happens in C, not by separate modules.

Study notes: When tracing symbols, expect `dw_pcm_*` helpers to live in the same linked module if `CONFIG_SND_DESIGNWARE_PCM=y/m`.
