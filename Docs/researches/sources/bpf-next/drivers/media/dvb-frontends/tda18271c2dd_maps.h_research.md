# Research: sources/bpf-next/drivers/media/dvb-frontends/tda18271c2dd_maps.h

Source group: `group-002127-d5a718fd6be2`
Grouped report: `Docs/researches/groups/group-002127-d5a718fd6be2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/tda18271c2dd_maps.h`
Purpose/integration: pure data header containing the tuner’s standard table and all frequency-to-parameter calibration/PLL/filter maps. `tda18271c2dd.c` includes it directly and relies on these tables for nearly every hardware decision.
Important symbols/configuration: `enum HF_S`, `m_StandardTable`, `m_BP_Filter_Map`, `m_RF_Cal_Map`, `m_KM_Map`, main/cal PLL maps, gain taper, temperature compensation, IR measurement, CID target, RF band map, and thermometer lookup arrays. Risks/study notes: this is effectively firmware-in-C; correctness depends on table integrity, and any change requires datasheet-level validation because code paths assume sentinel-terminated, monotonic maps.
