# Research: sources/bpf-next/sound/soc/amd/Kconfig

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/Kconfig`
Purpose: top-level AMD ASoC menu spanning older ACP machine drivers, ACP generations, config-selection helpers, and the newer common ACP subtree.

- Important config: legacy/machine-driver entries such as `SND_SOC_AMD_CZ_*`, hardware generation toggles (`SND_SOC_AMD_ACP3x`, `ACP5x`, `ACP6x`, `RENOIR`, `PS`), config-selection helper `SND_AMD_ACP_CONFIG`, and inclusion of `sound/soc/amd/acp/Kconfig`.
- Integration role: bridges two eras of AMD audio support in this subset: older monolithic machine/PCM drivers in `sound/soc/amd/` and newer decomposed ACP common drivers under `sound/soc/amd/acp/`.
- Dependencies: heavily ACPI/I2C/PCI/X86/SoundWire gated, with many codec selects wired into machine configs.
- Risks: naming is dense and overlapping; several configs depend on helper symbols that themselves auto-select more infrastructure, so enablement chains are easy to misread.
- Study notes: keep the older `acp-pcm-dma.c` path separate from the newer `acp/*.c` path when tracing runtime behavior.
