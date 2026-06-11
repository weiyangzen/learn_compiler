# Research: sources/bpf-next/sound/firewire/tascam/tascam.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/tascam/tascam.c`
- Purpose: Top-level TASCAM driver: model identification from config ROM, probe/remove/update, and subdevice creation.
- Important symbols: `model_specs[]` for `FW-1884`, `FW-1082`, `FW-1804`; `identify_model()` extracts an 8-byte model string from specific ROM words and chooses the spec; `snd_tscm_probe()` initializes transaction, streams, procfs, PCM, MIDI, hwdep; device ID table matches vendor/specifier/version.
- Dependencies: All TASCAM submodules and FireWire/ALSA core.
- Integration role: Composition root and model selector for the TASCAM FireWire family.
- Risks: Model detection depends on config ROM layout at fixed indexes 28/29; unsupported FE-8 is deliberately excluded despite overlapping register support.
- Study notes: Update path combines transaction re-registration with stream abort/update under mutex, reflecting that bus reset clears device-side async address registers.
