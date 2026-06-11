# Research: sources/bpf-next/include/sound/tas2770-tlv.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/tas2770-tlv.h`
Purpose: TLV metadata for TAS2770 HDA smart-amp controls. It defines register-address macros and two simple dB-scale TLVs for DVC and amp level; depends on `TASDEVICE_REG` from the common TAS device header. Integration role: used to expose sane ALSA control dB mappings without embedding tables.
