# Research: sources/bpf-next/sound/core/pcm_misc.c

Source group: `group-004209-7f9402d57a49`
Grouped report: `Docs/researches/groups/group-004209-7f9402d57a49_research.md`

## `sources/bpf-next/sound/core/pcm_misc.c`
- Purpose: PCM format metadata table plus helpers for format properties, silence patterns, and rate-mask/rate-list conversions.
- Important symbols: `pcm_formats[]` is the authoritative local table mapping `snd_pcm_format_t` to logical width, physical width, endian/signedness flags, and up to 8 bytes of canonical silence pattern.
- Format helpers: `snd_pcm_format_signed/unsigned/linear`, `snd_pcm_format_little_endian/big_endian`, `snd_pcm_format_width`, `snd_pcm_format_physical_width`, and `snd_pcm_format_size` all validate against that table.
- Silence helper: `snd_pcm_format_set_silence()` either `memset`s or pattern-copies based on signedness/physical width; this is used indirectly by playback silence fill paths in `pcm_lib.c`.
- Rate helpers: `snd_pcm_hw_limit_rates()` derives `rate_min/rate_max` from `snd_pcm_known_rates`; `snd_pcm_rate_to_rate_bit()` and reverse mapping bridge sample-rate integers and ALSA `SNDRV_PCM_RATE_*` bits.
- Special mask semantics: `snd_pcm_rate_mask_intersect()` treats `SNDRV_PCM_RATE_CONTINUOUS` and `SNDRV_PCM_RATE_KNOT` as dominant/sanitized categories rather than ordinary bit intersections.
- Integration role: utility layer consumed by configuration code (`pcm_native.c`) and transfer/silence logic (`pcm_lib.c`).
- Risks/study notes: formats with undefined `phys` or `signd/le == -1` intentionally reject some property queries; silence generation assumes valid physical widths and has optimized cases only for 2/3/4/8-byte patterns.
