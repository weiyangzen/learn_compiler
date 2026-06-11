# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-common.h

Source group: `group-004366-e0cf0edb20ba`
Grouped report: `Docs/researches/groups/group-004366-e0cf0edb20ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-afe-common.h`
- Purpose: shared MT8186 driver taxonomy and per-device private state.
- Important symbols: memif IDs, DAI IDs, IRQ IDs, MTKAIF protocol enums, default memif aliases (`PRIMARY`, `RECORD`, `MMAP_*`, etc.), MCK IDs, and `struct mt8186_afe_private`.
- Dependencies: includes `mt8186-reg.h` and the common AFE base framework. The private struct holds clock arrays, syscon regmaps, DAI private pointers, IRQ counters, xrun state, MTKAIF calibration data, and MCK rates.
- Integration role: this is the central index layer shared across PCM, GPIO, clock, and DAI files; most arrays and switch statements use these IDs.
- Risks: table-driven code elsewhere assumes these enum values stay aligned with memif/IRQ metadata arrays; the private struct contains several typo-prone fields (`mtkaif_looback*`) and many loosely typed integers, so misuse is easy.
- Study notes: understanding this header first makes the rest of the MT8186 files much easier, because nearly every cross-file switch and array index comes from here.
