# Research: sources/bpf-next/include/uapi/sound/compress_params.h

Source group: `group-003887-db9696886946`
Grouped report: `Docs/researches/groups/group-003887-db9696886946_research.md`

## `sources/bpf-next/include/uapi/sound/compress_params.h`
- Purpose: Codec/stream capability schema for compressed offload, covering codec IDs, profile/mode/format bitmasks, codec-specific option unions, capability descriptors, and the main `snd_codec` parameter block.
- Important symbols/config: codec IDs `SND_AUDIOCODEC_*`; bitmask namespaces for profiles/modes/formats/rate control; codec-specific structs (`snd_enc_vorbis`, `snd_enc_flac`, `snd_dec_flac`, `snd_dec_opus`, etc.); `union snd_codec_options`; `struct snd_codec_desc`; `struct snd_codec`.
- Dependencies: only `<linux/types.h>`.
- Integration role: companion schema to `compress_offload.h`; driver capability queries and stream setup pass these structs across the ABI.
- Risks: many semantics are codec-specific and only documented in comments; fields can be ignored depending on encoder/decoder direction. Bitmask spaces are compact but non-self-describing, so tooling must map values carefully. Packed/aligned unions make binary compatibility sensitive.
- Study notes: think of it as a declarative codec catalog. `snd_codec_desc` describes what the DSP can do; `snd_codec` describes one requested configuration.
