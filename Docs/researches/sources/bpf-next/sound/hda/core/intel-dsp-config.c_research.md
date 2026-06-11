# Research: sources/bpf-next/sound/hda/core/intel-dsp-config.c

Source group: `group-004227-dfb01a7435e4`
Grouped report: `Docs/researches/groups/group-004227-dfb01a7435e4_research.md`

## `sources/bpf-next/sound/hda/core/intel-dsp-config.c`
- Purpose: Policy engine for choosing Intel audio stack mode (`legacy`, `SST`, `SOF`, `AVS`) from PCI/ACPI identity, DMI quirks, NHLT DMIC data, and SoundWire presence.
- Important symbols: module param `dsp_driver`; flag bits `FLAG_SST`, `FLAG_SOF`, `FLAG_*_ONLY_IF_DMIC`, `FLAG_*_ONLY_IF_SOUNDWIRE`; large `config_table[]` and `acpi_config_table[]`; probe entry points `snd_intel_dsp_driver_probe()` and `snd_intel_acpi_dsp_driver_probe()`.
- Dependencies/config: Heavy compile-time gating with `IS_ENABLED(CONFIG_...)`; runtime uses ACPI presence checks, NHLT parsing (`intel_nhlt_*`), SoundWire ACPI scan, DMI matching, PCI class codes, and codec HID matching (`essx_83x6`).
- Integration role: Central selection point consumed by Intel audio drivers before binding a concrete implementation. Table order is explicitly authoritative: first matching entry wins.
- Risks: Behavior is highly quirk-table dependent; adding a new device often means inserting in the correct position rather than appending. Fallbacks differ by build (`CONFIG_SND_HDA_INTEL`) and by PCI class, so misclassified hardware can land on legacy unexpectedly.
- Study notes: The codec-HID path is stricter than “ACPI device exists”: it also requires NHLT SSP/I2S endpoints. SOF/SST conditional flags are resolved after the table match, not during lookup.
