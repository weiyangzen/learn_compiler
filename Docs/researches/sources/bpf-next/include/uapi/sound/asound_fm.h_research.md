# Research: sources/bpf-next/include/uapi/sound/asound_fm.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/asound_fm.h`
- Purpose: ALSA direct-FM/OPL2/OPL3 UAPI for controlling legacy FM synthesis voices, notes, global params, and SBI patch data.
- Important symbols/config: mode constants `SNDRV_DM_FM_MODE_OPL2/OPL3`; core structs `snd_dm_fm_info`, `snd_dm_fm_voice`, `snd_dm_fm_note`, `snd_dm_fm_params`, `sbi_patch`; ioctl set `SNDRV_DM_FM_IOCTL_*`; legacy OSS ioctl numbers and patch keys `FM_KEY_*`.
- Dependencies: no explicit includes here; it relies on ioctl macros being available from prior inclusion context in normal ALSA builds.
- Integration role: specialized hwdep-facing ABI for vintage FM-capable devices/drivers, exposing register-level-ish synthesis programming to userspace.
- Risks: field widths are documented in comments but stored in full bytes/ints, so valid ranges are semantic rather than type-enforced. The lack of explicit include dependencies in this snippet means standalone inclusion may fail unless surrounding headers provide `_IO*`.
- Study notes: compact file; the key distinction is per-voice operator programming (`snd_dm_fm_voice`) vs note trigger (`snd_dm_fm_note`) vs global rhythm/depth config (`snd_dm_fm_params`).
