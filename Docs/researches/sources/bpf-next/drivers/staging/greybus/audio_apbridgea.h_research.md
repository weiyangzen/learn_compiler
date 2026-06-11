# Research: sources/bpf-next/drivers/staging/greybus/audio_apbridgea.h

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_apbridgea.h`
- Purpose: on-wire ABI definitions for the APBridgeA audio protocol.
- Important symbols: request type constants, PCM format/rate bitmasks, TX/RX direction bits, packed request structs.
- Dependencies/integration: consumed by `audio_apbridgea.c` and `audio_codec.c`.
- Risks: protocol assumptions are intentionally narrow and documented in comments; this is not a generic I2S description. Endianness is explicit with `__le16/__le32/__le64`, so structure layout is ABI-sensitive.
- Study notes: there are no response structs here because the helpers only send control requests.
