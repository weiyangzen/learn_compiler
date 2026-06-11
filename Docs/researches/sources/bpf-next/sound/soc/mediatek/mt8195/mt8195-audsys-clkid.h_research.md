# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-audsys-clkid.h

Source group: `group-004373-f45daba91a09`
Grouped report: `Docs/researches/groups/group-004373-f45daba91a09_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-audsys-clkid.h`
- Purpose: shared enum of audsys gate clock IDs.
- Important symbols/config:
  - `enum { CLK_AUD_AFE, ..., CLK_AUD_GASRC19, CLK_AUD_NR_CLK }`
- Dependencies:
  - Ordering must stay aligned with `aud_clks[]` and any `afe_priv->lookup[]` or ID-based consumers.
- Integration role: stable index space for the audsys gate array and clock lookup storage.
- Risks:
  - Pure ordinal ABI inside the driver; inserting/reordering entries without updating users will misbind clocks.
- Study notes:
  - Compare this enum directly against `aud_clks[]` to understand clock coverage.
