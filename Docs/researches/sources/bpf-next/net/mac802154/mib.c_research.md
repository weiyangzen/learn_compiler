# Research: sources/bpf-next/net/mac802154/mib.c

Source group: `group-004099-9c205cb5e094`
Grouped report: `Docs/researches/groups/group-004099-9c205cb5e094_research.md`

## `sources/bpf-next/net/mac802154/mib.c`
- Purpose: netdevice-facing wrappers around LLSEC state and channel-setting operations.
- Important symbols: `mac802154_dev_set_page_channel`, `mac802154_{get,set}_params`, `{add,del}_{key,dev,devkey,seclevel}`, table lock/get/unlock helpers.
- Dependencies: `IEEE802154_DEV_TO_SUB_IF`, `driver-ops.h`, `llsec.c`; serializes through `sdata->sec_mtx`.
- Integration role: this is the boundary used by MLME/cfg802154 code to mutate or inspect the per-interface security PIB.
- Risks: wrappers assume `ARPHRD_IEEE802154` and use `BUG_ON`; misuse is fatal rather than recoverable.
- Study notes: `get_table` returns the live internal LLSEC table pointer and requires caller-managed `lock_table`/`unlock_table`.
