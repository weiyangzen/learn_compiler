# Research: sources/bpf-next/sound/soc/intel/boards/sof_sdw.c

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_sdw.c`
- Purpose: Generic SOF SoundWire machine driver that composes SoundWire, SSP, DMIC, HDMI, BT-offload, and echo-reference BE links from discovered endpoints and many platform quirks.
- Important symbols/config: `sof_sdw_quirk` plus large DMI/SSID tables govern jack source, HDMI generation count, PCH DMIC, SSP ports, sidecar amps, codec mic/speaker behavior, and BT offload; `create_sdw_dailink()`/`create_sdw_dailinks()` translate parsed SoundWire endpoints into multi-CPU/multi-codec links with channel maps and optional sidecar handling; `create_*_dailinks()` adds SSP, DMIC, HDMI, BT, and loopback links; `mc_probe()` builds `asoc_sdw_mc_private`/`intel_mc_ctx`, creates links, emits `card->components` strings, and registers the card.
- Dependencies/integration: Depends heavily on `sound/soc_sdw_utils.h` helpers (`asoc_sdw_*`), `sof_sdw_hdmi.c`, and `hda_dsp_common`. It also consumes subsystem-ID quirks via `snd_pci_quirk_lookup_id()`.
- Risks/study notes: This file is the most configuration-dense piece in the set. Link creation depends on parsed endpoint metadata, DMI/SSID quirks, and runtime SoundWire topology. Several quirks are explicitly marked deprecated/no longer supported but still logged if set. The final loopback BE is intentionally always appended.
