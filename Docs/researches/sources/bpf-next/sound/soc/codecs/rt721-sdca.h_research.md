# Research: sources/bpf-next/sound/soc/codecs/rt721-sdca.h

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt721-sdca.h`
- Purpose: RT721 SDCA shared types and hardware map.
- Important symbols: `struct rt721_sdca_priv` stores both regmaps, component/slave pointers, PM/init flags, interrupt bookkeeping, jack work items, and mute state for FU0F/FU1E; `struct rt721_sdca_dmic_kctrl_priv` carries per-control metadata for multichannel DMIC controls.
- Configuration surface: defines vendor NIDs/index registers, SDCA entities/controls/channels, HID buffer addresses, sample-rate indices from `8 kHz` through `768 kHz`, and AIF IDs.
- Dependencies: shared by both RT721 codec and bus files.
- Integration role: provides the device-specific entity/control IDs consumed by `SDW_SDCA_CTL(...)` calls throughout the driver.
- Risks: `jd_src` is populated from device properties but is not used in visible control flow; the large constant set mixes analog vendor blocks and SDCA entities, so readability depends on cross-referencing call sites.
- Study notes: the presence of both `FUNC_NUM_*` and many `RT721_*_ENT_*` identifiers reflects the SDCA model: function number selects the SDCA function, entity/control IDs select the endpoint within that function.
