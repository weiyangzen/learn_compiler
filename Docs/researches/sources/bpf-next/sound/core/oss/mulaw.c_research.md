# Research: sources/bpf-next/sound/core/oss/mulaw.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/oss/mulaw.c`
- Purpose: PCM plugin for µ-law <-> linear PCM conversion.
- Important symbols: codec primitives `linear2ulaw()` / `ulaw2linear()`, `struct mulaw_priv`, encode/decode workers, builder `snd_pcm_plugin_build_mulaw()`.
- Integration: plugs into the OSS PCM plugin framework; chooses direction based on whether source or destination format is `SNDRV_PCM_FORMAT_MU_LAW`.
- Key behavior: converts through signed 16-bit samples, with helper logic to adapt between native linear sample layout and the intermediate s16 representation, including endian and signedness fixes.
- Risks: builder only accepts unchanged rate/channel count and requires the non-µ-law side to be linear PCM. Conversion loops assume byte-aligned channel area metadata.
- Study notes: `init_data()` contains the native-format packing rules, including the special-case offset behavior for formats like 24-bit samples stored in larger containers.
