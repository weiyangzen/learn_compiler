# Research: sources/bpf-next/sound/soc/amd/acp/Kconfig

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp/Kconfig`
Purpose: Kconfig for the newer modular AMD ACP common stack.

- Important config: common layers (`SND_SOC_AMD_ACP_COMMON`, `..._PDM`, `..._I2S`, `..._PCM`, `..._PCI`, `..._MACH`), generation-specific drivers (`SND_AMD_ASOC_RENOIR`, `REMBRANDT`, `ACP63`, `ACP70`), and machine/SoundWire helper symbols.
- Integration role: defines the decomposed ACP architecture used by `sound/soc/amd/acp/*`, where PCI/common/PCM/I2S/PDM/machine roles are separate modules.
- Dependencies: largely `X86 && PCI && ACPI`, with SoundWire/I2C gating for machine layers.
- Risks: many symbols are invisible helper toggles; understanding selection chains requires reading both this file and `acp/Makefile`.
- Study notes: this subtree is distinct from the older `acp-pcm-dma.c` design even though the names overlap.
