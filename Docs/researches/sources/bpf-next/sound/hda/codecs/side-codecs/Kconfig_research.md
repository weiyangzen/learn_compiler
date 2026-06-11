# Research: sources/bpf-next/sound/hda/codecs/side-codecs/Kconfig

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/Kconfig`
Kconfig definitions for HDA “side-codec” support modules, especially Cirrus CS35L41/CS35L56 and TI TAS2781 transports over I2C/SPI plus the shared component library and Cirrus KUnit tests. Important configuration relationships are `select` chains into `SND_HDA_GENERIC`, `FW_CS_DSP`, `SND_SOC_*` libraries, and `depends on` guards for ACPI/EFI/SND_SOC/bus types; `SND_HDA_CIRRUS_SCODEC_KUNIT_TEST` is test-only and gated on `KUNIT`. Integration role is build-time feature composition and autoload expectations for side-amp companions used with HDA codecs such as ALC287. Risk/study note: many side-codec features are only available when both HDA and ASoC/Cirrus support stacks are enabled, so config mismatches can silently remove runtime functionality.
