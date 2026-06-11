# Research: sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-38x.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/mvebu/pinctrl-armada-38x.c`
- Armada 38x MPP description file for the mvebu core, with variant-gated function availability for 88F6810/6820/6828.
- Important symbols are the variant bitmask enum (`V_88F6810`, `V_88F6820`, `V_88F6828`), the `MPP_VAR_FUNCTION()` entries in `armada_38x_mpp_modes[]`, and probe-time `soc->variant = (unsigned)device_get_match_data(&pdev->dev) & 0xff`.
- Integration is the normal simple-MMIO mvebu path. Study note: this file is the clearest example of one mode table being reused across multiple SoC variants, with per-function visibility filtered by variant flags rather than separate tables.
