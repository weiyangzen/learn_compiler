# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_core.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_core.c`
Purpose: shared family core for tx entry, stop/remove/chanctx operations, TSF, ethtool stats, PM wrappers, firmware capability probing, firmware loading, and wiphy setup.

Important symbols/configuration: interface combinations; `mt792x_tx()` with MLO address rewriting and PM-aware queueing; `mt792x_init_wiphy()` advertises CNM-dependent ROC/chanctx support and EHT/HE AMPDU limits; `mt792x_get_mac80211_ops()` disables real chanctx/ROC ops when firmware lacks `MT792x_FW_CAP_CNM`; `mt792x_load_firmware()` loads patch plus RAM image and enables WoWLAN.

Dependencies/integration: central glue between mac80211, mt76, firmware capabilities discovered from the firmware trailer, PM ownership helpers, and transport-independent device lifecycle.

Risks/study notes: this file hides substantial behavior behind PM wrappers and capability-driven op patching, so effective mac80211 behavior depends on firmware metadata, not just compile-time code. MLO header address rewriting in `mt792x_tx()` is a subtle path worth tracing with callers.
