# Research: sources/bpf-next/sound/soc/sof/intel/Kconfig

Source group: `group-004388-eca1bcffaa44`
Grouped report: `Docs/researches/groups/group-004388-eca1bcffaa44_research.md`

## `sources/bpf-next/sound/soc/sof/intel/Kconfig`
- Purpose: top-level Kconfig for Intel SOF platform enablement, splitting ACPI Atom/Broadwell paths from PCI HDA/cAVS/ACE paths and exposing optional HDA link, HDA codec, and SoundWire support.
- Important symbols: `SND_SOC_SOF_INTEL_TOPLEVEL` gates the subtree; `SND_SOC_SOF_INTEL_COMMON` pulls in core SOF/ACPI/Xtensa/Intel machine support; per-platform symbols (`SND_SOC_SOF_BAYTRAIL`, `..._BROADWELL`, `..._APOLLOLAKE`, `..._CANNONLAKE`, `..._LUNARLAKE`, etc.) select shared intermediate configs like `SND_SOC_SOF_INTEL_SKL`, `..._APL`, `..._CNL`, `..._MTL`, `..._LNL`.
- Configuration dependencies: ACPI-only platforms sit under `if SND_SOC_SOF_ACPI`; HDA-era platforms sit under `if SND_SOC_SOF_PCI`; `SND_SOC_SOF_HDA_GENERIC` in turn unlocks user-visible `SND_SOC_SOF_HDA_LINK` and `SND_SOC_SOF_HDA_AUDIO_CODEC`; SoundWire is guarded by `ACPI && SOUNDWIRE` plus module/built-in consistency checks.
- Integration role: this file defines the build graph consumed by the local `Makefile`, and encodes platform family inheritance through `select` chains rather than user-facing menus for most internal pieces.
- Risks/study notes: many symbols are intentionally non-user-selectable, so tracing effective enablement requires following `select` chains; several platforms select both `IPC3` and `IPC4`, meaning runtime code must branch on `sdev->pdata->ipc_type`; comments also document support quality differences, e.g. Broadwell marked limited and Skylake/KabyLake intended for developers.
