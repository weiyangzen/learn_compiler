# Research: sources/bpf-next/sound/soc/img/img-spdif-in.c

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/img-spdif-in.c`
- Purpose: SPDIF capture CPU DAI driver with configurable clock-recovery parameters, ALSA controls for status/lock tuning, runtime PM, and DMAengine PCM hookup.
- Important symbols: `struct img_spdif_in` stores tracking, lock thresholds, single- vs multi-frequency acquisition settings, active flag, and cached write-only ACLKGEN registers; `img_spdif_in_do_clkgen_single/multi()` compute nominal/hold increments from `clk_sys`; mixer controls expose IEC958 status, multi-frequency tables, TRK, and lock thresholds; `img_spdif_in_trigger()` starts/stops lock acquisition by setting `SRT`/`SRD`.
- Dependencies: needs clock `sys`, optional reset `rst`, runtime PM, DMAengine PCM, and the ALSA control layer. Supports only 2-channel `S32_LE`.
- Integration role: CPU capture endpoint for SPDIF input with a richer control plane than the other IMG drivers, allowing userspace to inspect channel status and tune lock behavior.
- Risks: many control writes are rejected while `active` to avoid inconsistent hardware state; multi-frequency mode depends on userspace supplying up to four sane rates. Write-only ACLKGEN registers must be shadowed in RAM for suspend/resume.
- Study notes: this file is a good example of an ASoC CPU DAI exposing non-audio ALSA controls tightly coupled to hardware acquisition logic, not just PCM streaming knobs.
