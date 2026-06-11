# Research: sources/bpf-next/include/uapi/sound/hdspm.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/uapi/sound/hdspm.h`
Purpose: UAPI for RME HDSPM ALSA hwdep/ioctl control: peak/RMS meters, config, LTC, status, version, and matrix mixer access. Key ABI is fixed-size arrays (`64` channels), stable enum-backed fields, and indirect mixer access via `struct hdspm_mixer_ioctl`; risk is strict userspace/kernel layout coupling and card-specific union growth.
