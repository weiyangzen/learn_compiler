# Research: sources/bpf-next/sound/soc/intel/boards/Kconfig

Source group: `group-004360-1c94a5974168`
Grouped report: `Docs/researches/groups/group-004360-1c94a5974168_research.md`

## `sources/bpf-next/sound/soc/intel/boards/Kconfig`
- **Purpose:** Top-level Kconfig menu for Intel ASoC machine drivers under `sound/soc/intel/boards`, covering CATPT, SST Atom, SOF HDA/I2S/SoundWire, and a few helper/common submodules.
- **Important symbols/config:** `SND_SOC_INTEL_MACH` gates the menu; `SND_SOC_INTEL_USER_FRIENDLY_LONG_NAMES` changes how machine drivers expose long card names/components metadata; helper/common tristates like `SND_SOC_INTEL_HDA_DSP_COMMON`, `...SOF_MAXIM_COMMON`, `...SOF_BOARD_HELPERS` are internal shared modules selected by board drivers.
- **Dependency structure:** Most board configs depend on bus/firmware plumbing (`I2C`, `SPI_MASTER`, `ACPI`, `MFD_INTEL_LPSS`, `X86_INTEL_LPSS`, `SND_HDA_CODEC_HDMI`, `SOUNDWIRE`) and select codec drivers plus small common support libraries.
- **Integration role:** This file is the feature matrix that decides which machine-driver objects in the local `Makefile` build, and it encodes platform family partitioning: Broadwell/Haswell, Baytrail/Cherrytrail/Braswell, SOF HDA-link boards, and SoundWire boards.
- **Risks:** Several configs are marked deprecated and merely `imply` newer generic SOF drivers; users can still enable them, so compatibility relies on old aliases staying valid. Complex `depends on` expressions are easy to misread and can hide why a board option is unavailable.
- **Study notes:** The repeated pattern is “board config selects codec + shared helper modules”. The `USER_FRIENDLY_LONG_NAMES` option matters because several later drivers build `components`/`long_name` strings conditionally.
