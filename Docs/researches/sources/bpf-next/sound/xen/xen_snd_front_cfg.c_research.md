# Research: sources/bpf-next/sound/xen/xen_snd_front_cfg.c

Source group: `group-004412-36d466d05757`
Grouped report: `Docs/researches/groups/group-004412-36d466d05757_research.md`

## `sources/bpf-next/sound/xen/xen_snd_front_cfg.c`
- Purpose: parses XenStore sound-card/device/stream configuration and converts it into ALSA `snd_pcm_hardware` capability structures and stream topology.
- Important symbols/configuration: supported rate/format tables `CFG_HW_SUPPORTED_RATES`/`CFG_HW_SUPPORTED_FORMATS`; default hw template `SND_DRV_PCM_HW_DEFAULT`; parsers `cfg_hw_rates`, `cfg_formats`, `cfg_read_pcm_hw`, `cfg_device`, `cfg_stream`, `xen_snd_front_cfg_card`.
- Dependencies: XenBus key/value reads, Xen sound protocol string constants, ALSA hw capability flags.
- Integration role: builds `front_info->cfg`, including per-card, per-device, and per-stream hw caps with inheritance/override behavior, and assigns monotonically increasing stream indices used later for event-channel arrays.
- Risks: parser silently ignores unknown rate/format tokens. `name_short`/`name_long` in `xen_front_cfg_card` are never filled by shown code, so later ALSA card naming may depend on zeroed/default contents. Max streams per device is capped at `VSND_MAX_STREAM`.
- Study notes: study the inheritance chain carefully: defaults -> card overrides -> device overrides -> stream overrides.
