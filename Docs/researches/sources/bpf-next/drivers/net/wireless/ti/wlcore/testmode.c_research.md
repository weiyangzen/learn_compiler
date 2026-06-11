# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/testmode.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/testmode.c`
- Purpose: cfg80211 testmode/netlink command handler for manufacturing/diagnostic access, including raw test/configure/interrogate, PLT mode control, FEM detect, and MAC retrieval.
- Important symbols/configuration: defines stable testmode command/attribute enums and `wl1271_tm_policy`; `WL1271_TM_MAX_DATA_LENGTH` caps netlink payload size. `wl1271_tm_cmd()` is the dispatch entry registered in `ieee80211_ops`.
- Dependencies: cfg80211 testmode reply helpers, runtime PM, firmware command helpers (`wl1271_cmd_test/interrogate/configure`), and PLT lifecycle functions from `main.c`.
- Integration role: optional diagnostics API exposed through nl80211 testmode, with some ABI compatibility preserved by retaining unused command IDs.
- Risks: several commands require the core to be `WLCORE_STATE_ON`, while `GET_MAC` requires PLT mode. In `PLT_CHIP_AWAKE` mode, only `SET_PLT_MODE` is allowed. The ABI is effectively frozen by numeric command IDs and attribute meanings.
- Study notes: `wl1271_tm_detect_fem()` temporarily enters PLT detect mode, replies with `wl->fem_manuf`, then always stops PLT; that flow is a good example of how testmode wraps core state transitions.
