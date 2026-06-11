# Research: sources/bpf-next/sound/soc/codecs/sigmadsp.c

Source group: `group-004319-e06129c17103`
Grouped report: `Docs/researches/groups/group-004319-e06129c17103_research.md`

## `sources/bpf-next/sound/soc/codecs/sigmadsp.c`
Purpose: Core SigmaStudio firmware loader and runtime control manager, shared across SigmaDSP-backed codecs. Important symbols: firmware parsers for v1 actions and v2 chunked blobs, `struct sigmadsp_control`/`struct sigmadsp_data`, exported lifecycle APIs `devm_sigmadsp_init()`, `sigmadsp_attach()`, `sigmadsp_setup()`, `sigmadsp_reset()`, and control handlers that cache non-readback values. Integration: loads firmware via `request_firmware()`, validates magic/CRC/version, builds program/control lists, creates ALSA byte controls on attach, programs matching data blocks on samplerate changes, and replays cached control values when controls become active again. Risks/study notes: samplerate gating is central and based on bitmasks from firmware chunks; readback controls intentionally bypass caching because firmware may update them; failed setup calls `sigmadsp_reset()`, deactivating controls until a later successful reprogram.
