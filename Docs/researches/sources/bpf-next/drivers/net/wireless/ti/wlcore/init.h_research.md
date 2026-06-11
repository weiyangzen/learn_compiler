# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/init.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/init.h`
- Purpose: public declarations for initialization helpers implemented in `init.c` and related files.
- Important symbols: `wl1271_hw_init`, `wl1271_init_vif_specific`, `wl1271_init_templates_config`, `wl1271_init_pta`, `wl1271_init_energy_detection`, `wl1271_init_ap_rates`, `wl1271_ap_init_templates`, and `wl1271_sta_hw_init`.
- Integration role: gives other wlcore source files a stable init API surface without exposing internal static helpers.
- Dependencies: includes `wlcore.h` for shared core types.
- Study notes: useful as a compact index of the init entry points worth tracing in `init.c`.
