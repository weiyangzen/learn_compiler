# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/debug.c

Source group: `group-002862-56ad2945956c`
Grouped report: `Docs/researches/groups/group-002862-56ad2945956c_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/debug.c`
- Purpose: optional debug implementation behind `CONFIG_RTLWIFI_DEBUG`, covering log printers and a debugfs tree for register/CAM/BT coexist inspection and direct writes.
- Important symbols/configuration: `_rtl_dbg_print()`, `_rtl_dbg_print_data()`, `rtl_debug_add_one()/remove_one()`, top-level debugfs directory management, and writable debugfs nodes `write_reg`, `write_h2c`, `write_rfreg`.
- Dependencies: debugfs, seq_file, module params, register access helpers (`rtl_read_*`, `rtl_write_*`, `rtl_get_bbreg`, `rtl_get_rfreg`), CAM map indices, and BT coexist hooks.
- Integration role: diagnostic surface for live hardware state across MAC/BB/RF/CAM pages and firmware H2C injection.
- Risks: writable debugfs nodes can directly poke registers/RF/firmware commands with minimal validation; CAM dump polling loop reuses a decrementing counter and depends on hardware clearing bits promptly.
- Study notes: the `rtl_debugfs_priv` wrapper is the key pattern; page-series macros generate many nearly identical debugfs files from one callback.
