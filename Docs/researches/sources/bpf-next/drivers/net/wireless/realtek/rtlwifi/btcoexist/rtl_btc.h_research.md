# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/rtl_btc.h

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/rtl_btc.h`
- Purpose: public rtlwifi-side declarations for the coexist wrapper layer.
- Important symbols/configuration: prototypes for lifecycle/event notifications, query helpers (`rtl_btc_get_lps_val`, `rtl_btc_get_ampdu_cfg`, etc.), and hardware-programmed value readers like `rtl_get_hwpg_bt_exist()`.
- Dependencies/integration: included by rtlwifi components that need coexist services or need the `rtl_btc_ops` table.
- Risks: minimal in the header itself; it mostly mirrors `rtl_btc.c`.
- Study notes: use alongside `rtl_btc.c` to see which wrapper APIs are intended to be called externally.
