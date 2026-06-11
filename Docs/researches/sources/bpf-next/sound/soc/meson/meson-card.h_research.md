# Research: sources/bpf-next/sound/soc/meson/meson-card.h

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/meson-card.h`
Purpose: Public interface for the Meson card utility layer. Important symbols: `struct meson_card_match_data` with `add_link()` callback, `struct meson_card` wrapper holding match data, `snd_soc_card`, and per-link private data array, plus exported helpers for DAIFMT parsing, sysclk setup, link allocation/parsing, and probe/remove. Dependencies/integration: included by Meson machine drivers and utilities to share the same dynamic card-building contract. Risks/study notes: `link_data` is typeless `void **`, so callers must manage per-link casting and lifetime carefully.
