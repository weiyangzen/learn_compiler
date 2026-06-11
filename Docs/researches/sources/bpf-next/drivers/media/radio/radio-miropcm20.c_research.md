# Research: sources/bpf-next/drivers/media/radio/radio-miropcm20.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-miropcm20.c`
- Purpose: singleton ISA/V4L2 radio driver for the Miro PCM20, with RDS data surfaced as V4L2 controls rather than read() blocks.
- Key symbols/config: `struct pcm20`, `rds_cmd()` bit-bangs the ACI RDS port, `pcm20_setfreq()` translates V4L2 frequency units to ACI tune commands, `pcm20_thread()` polls RDS every 2s and updates `V4L2_CID_RDS_RX_*` controls; module param `radio_nr`.
- Dependencies/integration: hard-depends on `snd_miro_aci` from ALSA (`snd_aci_get_aci()`, `snd_aci_cmd()`), uses the V4L2 control/event framework and a per-device `video_device` mutex.
- Risks/study notes: many hardware magic constants/delays; `rds_write()` ignores per-byte write failures; RDS thread accesses device state outside the `video_device` lock; this is a good example of legacy hardware-specific protocol glue wrapped in modern V4L2 control APIs.
