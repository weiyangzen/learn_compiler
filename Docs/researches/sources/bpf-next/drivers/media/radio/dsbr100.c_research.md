# Research: sources/bpf-next/drivers/media/radio/dsbr100.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/radio/dsbr100.c`
- Purpose: USB FM radio receiver driver for D-Link DSB-R100 / Gemtek USB Radio 21, exposing a simple V4L2 radio+tuner node while leaving audio transport to analog wiring.
- Important symbols/deps: `struct dsbr100_device`, USB vendor commands `DSB100_TUNE`/`DSB100_ONOFF`, frequency conversion in `dsbr100_setfreq()`, status via `dsbr100_getstat()`, mute control through `V4L2_CID_AUDIO_MUTE`, USB suspend/resume/disconnect lifecycle.
- Integration/risk/study notes: signal strength is fake and stereo status doubles as station detect; muted state suppresses tune writes until re-enabled. Risks are vendor-protocol opacity and limited telemetry, acknowledged in comments.
