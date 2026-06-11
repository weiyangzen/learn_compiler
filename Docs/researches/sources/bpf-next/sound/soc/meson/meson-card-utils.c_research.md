# Research: sources/bpf-next/sound/soc/meson/meson-card-utils.c

Source group: `group-004376-fcd36f378c40`
Grouped report: `Docs/researches/groups/group-004376-fcd36f378c40_research.md`

## `sources/bpf-next/sound/soc/meson/meson-card-utils.c`
Purpose: Shared Meson sound-card utility layer for link allocation, DT parsing, FE/BE setup, sysclk programming, and card probe/remove bookkeeping. Important symbols: `meson_card_i2s_set_sysclk()` drives codec DAIs then CPU DAI based on `rate * mclk_fs`; `meson_card_parse_daifmt()` derives master/slave flags from phandles; `meson_card_set_be_link()` and `_set_fe_link()` construct backend/frontend link metadata; `meson_card_probe()` parses model/routing/widgets, builds links, aux-devs, and registers the card. Dependencies: ASoC core, OF parsers, dynamic memory helpers, and the `meson_card_match_data` callback contract. Integration role: reusable substrate for GX-family machine drivers, keeping policy split between generic card assembly and SoC-specific link classification. Risks/study notes: `meson_card_reallocate_links()` frees the newly reallocated `links` buffer on `ldata` allocation failure, which is correct only because old pointers are still held in `priv`; consumers must also remember explicit OF node cleanup via `meson_card_clean_references()`.
