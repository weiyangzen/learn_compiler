# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_CfoTracking.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_CfoTracking.c`
Implements CFO-based crystal-capacitance and ATC tracking. It reads current crystal cap, toggles ATC, resets/init state, consumes CFO-tail samples, and periodically adjusts crystal cap based on average CFO and link state. Key symbols are `ODM_CfoTrackingReset`, `ODM_CfoTrackingInit`, `ODM_CfoTracking`, and `odm_parsing_cfo`. Dependencies: `struct cfo_tracking`, BB register macros `REG_MAC_PHY_CTRL` and `ODM_REG(BB_ATC)`, and PHY register accessors. Integration role: watchdog-time RF calibration subroutine fed by RX PHY-status parsing in `odm_HWConfig.c`. Risks/study notes: logic only handles one-entry linked cases, explicitly disables adjustment under BT, and only path A CFO is used for `CFO_ave`.
