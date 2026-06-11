# Research: sources/bpf-next/include/uapi/sound/hdsp.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/hdsp.h`
- Purpose: ALSA hwdep UAPI for RME HDSP devices, exposing meter data, configuration, firmware upload, hardware version, mixer matrix, and 9632 AEB status.
- Important symbols/config: `HDSP_MATRIX_MIXER_SIZE`; `enum HDSP_IO_Type`; payload structs `hdsp_peak_rms`, `hdsp_config_info`, `hdsp_firmware`, `hdsp_version`, `hdsp_mixer`, `hdsp_9632_aeb`; ioctl namespace `SNDRV_HDSP_IOCTL_*`.
- Dependencies: optional `<linux/types.h>` under `__linux__`.
- Integration role: device-specific control ABI for HDSP-family cards over ALSA hwdep, especially useful for mixers/meters and firmware management.
- Risks: `hdsp_firmware` contains a raw userspace pointer with an implicit expected payload size from comments, so callers and kernel must agree exactly. Some arrays are card-family specific (`output_rms` comment for H96xx only), meaning fields may be partially meaningful depending on hardware type.
- Study notes: compact device-control header. The main schema patterns are fixed-size snapshots (`peak_rms`, `config_info`, `mixer`) plus a pointer-based firmware upload path.
