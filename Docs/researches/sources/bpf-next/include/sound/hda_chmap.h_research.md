# Research: sources/bpf-next/include/sound/hda_chmap.h

Source group: `group-003850-cca495d3c5ef`
Grouped report: `Docs/researches/groups/group-003850-cca495d3c5ef_research.md`

## `sources/bpf-next/include/sound/hda_chmap.h`
- Purpose: HDMI/HDA multichannel channel-allocation and channel-map helper API.
- Important symbols/configuration: `struct hdac_cea_channel_speaker_allocation`; `struct hdac_chmap_ops` with validation, TLV generation, PCM attachment, slot/channel mapping, and channel-count callbacks; `struct hdac_chmap`; helpers like `snd_hdac_channel_allocation()`, `snd_hdac_setup_channel_mapping()`, `snd_hdac_add_chmap_ctls()`.
- Dependencies: ALSA PCM and HDAudio headers.
- Integration role: centralizes CEA speaker allocation selection and runtime channel-map controls for HDA/HDMI-style devices.
- Risks: several hooks are overridable, so behavior may differ by codec/device. User-provided channel maps must be validated against both speaker allocation and hardware slot capabilities.
- Study notes: the key concepts are CA index, speaker mask, and ASP-slot channel assignment. The ops table shows where hardware-specific behavior plugs into generic HDMI channel-map logic.
