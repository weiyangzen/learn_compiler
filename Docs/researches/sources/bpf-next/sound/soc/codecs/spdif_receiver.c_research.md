# Research: sources/bpf-next/sound/soc/codecs/spdif_receiver.c

Source group: `group-004320-4ba96806cd2c`
Grouped report: `Docs/researches/groups/group-004320-4ba96806cd2c_research.md`

## `sources/bpf-next/sound/soc/codecs/spdif_receiver.c`
- Purpose: minimal stub ASoC component for SPDIF receive-only controllers that do not need a real codec; exposes one capture path from `"spdif-in"` to `"Capture"`.
- Important symbols/config: one DAPM input widget and route; `dir_stub_dai` named `"dir-hifi"` with very broad capture capabilities (`1..384` channels, `8000..768000` plus `128000`, IEC958 subframe support).
- Dependencies/integration/risks/study notes: platform driver matched by `"linux,spdif-dir"`; integrates by giving machine drivers a codec endpoint. Risk is intentionally low feature depth: no controls, no clocks, no validation beyond static capability advertisement, so board drivers must enforce any hardware-specific limits elsewhere.
