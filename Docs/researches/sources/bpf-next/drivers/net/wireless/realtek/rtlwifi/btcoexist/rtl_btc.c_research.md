# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/rtl_btc.c

Source group: `group-002861-3472177a1c37`
Grouped report: `Docs/researches/groups/group-002861-3472177a1c37_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/btcoexist/rtl_btc.c`
- Purpose: rtlwifi-facing wrapper layer. It allocates coexist contexts, exposes the `rtl_btc_ops` table, forwards driver lifecycle/events into the generic coexist backend, and parses BT MP firmware responses.
- Important symbols/configuration: `rtl_btc_operation` is the exported ops table; `rtl_btc_init_variables*()` allocate contexts and initialize them; `rtl_btc_btmpinfo_notify()` decodes mailbox responses into `bt_info`.
- Dependencies/integration: all real work is delegated to `exhalbtc_*`; this file is the glue used by the rest of the rtlwifi driver.
- Risks: `rtl_btc_btmpinfo_notify()` switches on mailbox `seq`, but the forbidden-slot case uses `BT_OP_GET_BT_FORBIDDEN_SLOT_VAL` instead of `BT_SEQ_GET_BT_FORB_SLOT_VAL`, so that response path appears mismatched; wifi-only wrappers call generic functions that are empty in `halbtcoutsrc.c`; `rtl_btc_is_bt_disabled()` itself notes `bt_disabled` may never be meaningfully initialized.
- Study notes: good entrypoint for control flow. Follow init (`rtl_btc_init_variables`), steady-state notifications, then `rtl_btc_btmpinfo_notify()` for BT mailbox data flow.
