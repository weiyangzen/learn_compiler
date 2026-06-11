# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_channel.h

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_channel.h`
- Purpose: declares the `vidtv_channel` abstraction and channel/PSI init APIs.
- Key symbols: `struct vidtv_channel` fields for service/program/streams/encoders/events linkage, `vidtv_channel_si_init()`, `vidtv_channels_init()`, `vidtv_channel_s302m_init()`.
- Integration/risk/study notes: channel objects are the source-of-truth model used by the mux to derive PSI and encoder lists; good study entry point before reading `vidtv_channel.c` and `vidtv_mux.c`.
