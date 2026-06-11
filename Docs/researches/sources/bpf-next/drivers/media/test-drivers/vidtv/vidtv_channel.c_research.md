# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_channel.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_channel.c`
- Purpose: builds hardcoded logical channels and synthesizes PSI tables (PAT/PMT/SDT/NIT/EIT) from them.
- Key symbols: `vidtv_channel_s302m_init()`, `vidtv_channel_*_cat_into_new()` helpers, `vidtv_channel_pmt_match_sections()`, `vidtv_channel_build_service_list()`, `vidtv_channel_si_init()`, `vidtv_channels_init()/destroy()`.
- Integration/risk/study notes: depends on PSI builders, mux state, and the `s302m` encoder; study the ownership model because the code clones descriptor/program/service trees extensively; visible logic risks include `vidtv_channel_build_service_list()` walking `desc` without resetting it per service and checking `s->descriptor->type` instead of `desc->type`, and `vidtv_channel_pmt_match_sections()` not resetting `head/tail` per channel, which can cross-contaminate PMT stream lists.
