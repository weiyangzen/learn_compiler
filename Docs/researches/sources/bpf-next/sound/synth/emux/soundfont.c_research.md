# Research: sources/bpf-next/sound/synth/emux/soundfont.c

Source group: `group-004403-c68c11c4f780`
Grouped report: `Docs/researches/groups/group-004403-c68c11c4f780_research.md`

## `sources/bpf-next/sound/synth/emux/soundfont.c`
- Purpose: generic ALSA soundfont loader/search layer for synth drivers, handling OSS-compatible patch formats, sample metadata/data ingestion, preset rebuilds, and GUS patch translation.
- Important symbols: `snd_soundfont_load()` dispatches patch opcodes; `open_patch()/close_patch()` gate one active client via `open_client`; `newsf()`, `sf_zone_new()`, `sf_sample_new()` build linked font/zone/sample state; `rebuild_presets()` and `snd_soundfont_search_zone()` maintain/query the preset index; exported helpers include `snd_sf_linear_to_log()`, `snd_sf_calc_parm_hold()`, `snd_sf_calc_parm_attack()`, `snd_sf_calc_parm_decay()`, `snd_sf_new()`, `snd_sf_free()`, and removal APIs.
- Dependencies/config: uses `copy_from_user()`, ALSA soundfont structs/constants from `<sound/soundfont.h>`, OSS legacy patch formats from `<sound/seq_oss_legacy.h>`, and driver callbacks in `sflist->callback` for sample allocation/free/reset against `snd_util_memhdr`.
- Integration role: sits between userspace patch upload tools and hardware-specific synth drivers; drivers provide memory/sample callbacks while this file owns logical font organization and preset aliasing.
- Risks: `load_info()` can create zones with `sample == NULL` until a later rebuild; alias recursion in `search_zones()` is capped at depth 5 but malformed mappings still suppress output; `snd_soundfont_remove_unlocked()` assumes locked entries stay at list tail/head order via monotonic counters; preset deletion logic is pointer-list sensitive.
- Study notes: pay attention to “shared” vs “locked” font semantics, rebasing in `load_data()`, and how `set_sample()` mutates voice offsets in place by adding sample base offsets.
