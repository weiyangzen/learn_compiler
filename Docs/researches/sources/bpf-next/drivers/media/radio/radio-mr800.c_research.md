# Research: sources/bpf-next/drivers/media/radio/radio-mr800.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-mr800.c`
- Purpose: USB FM radio driver for the AverMedia MR 800; handles control/tuning only, not audio transport.
- Key symbols/config: `amradio_send_cmd()` builds the 8-byte USB command envelope and optional follow-up phase; `amradio_set_freq()`, `amradio_set_mute()`, `amradio_set_stereo()`, `vidioc_s_hw_freq_seek()` implement core radio operations; module param `radio_nr`.
- Dependencies/integration: bulk USB transfers on fixed endpoints, V4L2 tuner/ioctl/control APIs, suspend/resume hooks, and `video_device.lock` for serialization.
- Risks/study notes: suspend/resume is explicitly marked unfinished; seek logic depends on firmware-specific magic buffer `buf`; shared `radio->buffer` is reused for command TX/RX state, so understanding call serialization matters.
