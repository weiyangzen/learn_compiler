# Research: sources/bpf-next/sound/firewire/motu/motu.c

Source group: `group-004217-80e9bb9ff7fd`
Grouped report: `Docs/researches/groups/group-004217-80e9bb9ff7fd_research.md`

## `sources/bpf-next/sound/firewire/motu/motu.c`
- Purpose: Top-level FireWire driver module: model matching, card naming, probe/remove/update, and subdevice creation order.
- Important symbols: `snd_motu_clock_rates[]` encodes mode-to-rate mapping used throughout protocol/PCM code; `motu_probe()` allocates `snd_card`, sets `motu->spec` from `driver_data`, registers async transactions, initializes streams, procfs, PCM, MIDI, hwdep, DSP parser, then registers card; `motu_id_table[]` maps config-ROM versions to per-model specs.
- Dependencies: ALSA card core, FireWire bus driver API, all MOTU submodules, and spec objects declared in protocol files.
- Integration role: Composition root for the driver; spec pointer identity is the primary dynamic-dispatch mechanism.
- Risks: Probe flow assumes all required subcomponents are available in the selected build; spec misassociation would corrupt protocol behavior broadly.
- Study notes: Bus `update` only re-registers the async address, while stream update/reset recovery lives elsewhere.
