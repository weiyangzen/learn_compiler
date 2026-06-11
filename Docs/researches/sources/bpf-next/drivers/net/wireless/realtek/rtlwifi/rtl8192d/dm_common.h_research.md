# Research: sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.h

Source group: `group-002867-134cb7c3da8b`
Grouped report: `Docs/researches/groups/group-002867-134cb7c3da8b_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtlwifi/rtl8192d/dm_common.h`
Purpose: shared DM constants and public entry points for RTL8192D-family drivers.

Important symbols/configuration: defines DIG thresholds (`DM_DIG_FA_*`), TX high-power levels, table sizes, rate-adaptation states, and thermal mapping sizes (`INDEX_MAPPING_NUM`). Public API exposes txpower tracking, false-alarm stats, DIG, EDCA turbo, and RA-mask init.

Dependencies/integration: included by both common RTL8192D code and the `rtl8192de` PCI variant. Constants here are consumed directly by `dm_common.c` and `rtl8192de/dm.c`.

Risks/study notes: this header is a policy surface: changing thresholds here changes watchdog/runtime behavior globally. Names are hardware/firmware-tuned rather than self-describing.
