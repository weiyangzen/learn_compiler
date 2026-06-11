# Research: sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda.c

Source group: `group-004222-f08ba3bfad41`
Grouped report: `Docs/researches/groups/group-004222-f08ba3bfad41_research.md`

## `sources/bpf-next/sound/hda/codecs/side-codecs/cs35l41_hda.c`
Large Cirrus CS35L41 HDA side-amp driver handling ACPI property parsing, speaker-ID selection, runtime/system PM, register/IRQ setup, DSP firmware discovery and loading, calibration application, HDA playback hooks, ACPI mute notifications, and component binding into the parent HDA codec. Key symbols include `cs35l41_hda_probe()/remove()`, firmware request helpers that build `cirrus/cs35l41-*` filenames, `cs35l41_smart_amp()`, the playback state hooks, `cs35l41_hda_bind()`, and PM callbacks in `cs35l41_hda_pm_ops`; important configuration/state fields live in `struct cs35l41_hda`. Dependencies are extensive: regmap/regmap-irq, PM runtime, ACPI DSM, component framework, Cirrus DSP/firmware libraries, calibration EFI access, and HDA generic hooks. Main risks are asynchronous firmware work racing playback/PM, complex fallback filename logic, unsupported suspend behavior for some boost topologies, duplicate speaker-ID code versus `cirrus_scodec.c`, and heavy reliance on board-specific ACPI/_DSD correctness.
