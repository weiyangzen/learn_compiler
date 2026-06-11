# Research: sources/bpf-next/sound/soc/tegra/tegra210_peq.c

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_peq.c`
- Purpose: Tegra210 OPE parametric equalizer subdriver with default coefficients/shifts, RAM read/write helpers, ALSA controls, regmap policy, and DT child-regmap setup.
- Important symbols: `biquad_init_gains[]` and `biquad_init_shifts[]` seed all PEQ channels; `tegra210_peq_ram_get()/put()` expose channel RAM contents as ALSA controls; `tegra210_peq_save()` and `tegra210_peq_restore()` are called from OPE runtime PM.
- Dependencies/integration: uses `struct tegra210_ope` and its `peq_regmap`; DT child node must be named `equalizer`; controls are added onto the parent OPE component.
- Risks: `biquad_coeff_buffer` is a single global static buffer with no locking; `tegra210_peq_save()`/`restore()` iterate channels but reuse the same destination/source pointers, so only one per-channel buffer is actually retained in `struct tegra210_ope`, implying suspend/resume cannot preserve distinct per-channel PEQ state; RAM-backed controls bypass regcache semantics.
- Study notes: PEQ parameter controls use integer arrays rather than byte blobs, unlike MBDRC; regmap marks RAM data registers as precious to avoid cache/readback corruption.
