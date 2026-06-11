# Research: sources/bpf-next/sound/soc/codecs/bt-sco.c

Source group: `group-004273-8ddbf24617a2`
Grouped report: `Docs/researches/groups/group-004273-8ddbf24617a2_research.md`

## `sources/bpf-next/sound/soc/codecs/bt-sco.c`
- Minimal generic Bluetooth SCO codec component: defines DAPM endpoints for SCO RX/TX and two DAIs, one narrowband (`8 kHz`) and one wideband-capable (`8/16 kHz`), both mono S16_LE for playback/capture.
- Integration role is as a virtual codec endpoint for machine drivers rather than hardware control. Study note: the file is intentionally tiny; the main things to remember are the platform IDs/OF compatibles and that routing maps physical `RX` into capture and playback into physical `TX`.
