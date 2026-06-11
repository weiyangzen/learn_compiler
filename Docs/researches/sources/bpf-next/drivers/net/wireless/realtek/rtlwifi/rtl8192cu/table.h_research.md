# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.h

Source group: `group-002866-02f67e2ff8ed`
Grouped report: `Docs/researches/groups/group-002866-02f67e2ff8ed_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/table.h`
- Purpose: declarations and lengths for the CU static configuration tables.
- Important symbols: length macros for each table family and `extern` declarations for all arrays, including HP variants.
- Dependencies: used by `hw.c` and `phy.c`.
- Integration role: typed index of the register-table inventory.
- Risks: length constants must stay exactly aligned with the data definitions or table walkers will misstep.
- Study notes: useful for understanding which variant dimensions exist: 1T vs 2T, normal vs high-power, MAC vs PHY vs radio vs AGC, and PG overlays.
