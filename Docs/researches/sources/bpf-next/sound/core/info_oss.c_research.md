# Research: sources/bpf-next/sound/core/info_oss.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/info_oss.c`
- Purpose: OSS-emulation-facing `/proc/asound/oss/sndstat` support plus per-card/device string registry.
- Important symbols: `snd_oss_info_register()`, `snd_sndstat_proc_read()`, `snd_info_minor_register()`.
- Integration: stores strings in `snd_sndstat_strings[SNDRV_CARDS][SNDRV_OSS_INFO_DEV_COUNT]` under a mutex, then renders OSS-style status text including kernel version and card/device summaries.
- Dependencies: calls `snd_card_info_read_oss()` and uses `snd_oss_root` from the proc framework.
- Risks: registry entries are replaced by duplicating caller strings; unregistering is represented by `string == NULL`. The output is informational only and reflects the current string table, not dynamic probing.
- Study notes: despite the function name, `snd_info_minor_register()` here specifically installs the `sndstat` proc node for OSS emulation.
