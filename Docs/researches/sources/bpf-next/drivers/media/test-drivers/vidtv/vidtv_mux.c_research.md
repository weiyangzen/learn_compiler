# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_mux.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_mux.c`
- Purpose: MPEG-TS muxer: schedules PCR/SI emission, polls encoders, PES-packetizes access units, pads with null packets, and pushes packets to the bridge callback.
- Key symbols: PID-context hash helpers, `vidtv_mux_push_si()`, `vidtv_mux_push_pcr()`, `vidtv_mux_packetize_access_units()`, `vidtv_mux_poll_encoders()`, `vidtv_mux_tick()`, `vidtv_mux_init()/destroy()`.
- Integration/risk/study notes: depends on PSI writers, PES packetizer, channel model, encoder callbacks, and DVB frontend stats; visible high-risk bug: `vidtv_mux_packetize_access_units()` already advances `m->mux_buf_offset`, but `vidtv_mux_poll_encoders()` adds `au_nbytes` to `m->mux_buf_offset` again, causing double advancement; also PMT PID-context creation inside the PAT loop ignores allocation failure.
