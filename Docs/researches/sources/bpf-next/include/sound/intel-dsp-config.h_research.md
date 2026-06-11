# Research: sources/bpf-next/include/sound/intel-dsp-config.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/intel-dsp-config.h`
- Selector API for Intel audio stack choice on PCI/ACPI platforms.
- Important symbols: `SND_INTEL_DSP_DRIVER_*` enum and probe helpers `snd_intel_dsp_driver_probe` / `snd_intel_acpi_dsp_driver_probe`.
- Dependencies: PCI, ACPI ID sizing, Kconfig gating.
- Integration role: lets platform code choose legacy HDA vs SST/SOF/AVS paths.
- Risks/study notes: stub fallback returns `SND_INTEL_DSP_DRIVER_ANY`, so real policy only exists when `CONFIG_SND_INTEL_DSP_CONFIG` is enabled.
