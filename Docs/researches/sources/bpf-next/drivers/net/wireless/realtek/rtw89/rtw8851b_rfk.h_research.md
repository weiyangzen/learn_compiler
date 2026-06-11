# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk.h

Source group: `group-002899-48ae717675c0`
Grouped report: `Docs/researches/groups/group-002899-48ae717675c0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw89/rtw8851b_rfk.h`
- Purpose: public prototype header for the 8851B RFK layer.
- Important symbols/configuration: declares the calibration/control entry points used elsewhere: `rtw8851b_aack`, `rtw8851b_lck_*`, `rtw8851b_rck`, `rtw8851b_dack`, `rtw8851b_iqk`, `rtw8851b_rx_dck`, `rtw8851b_dpk*`, `rtw8851b_tssi*`, `rtw8851b_wifi_scan_notify`, and `rtw8851b_set_channel_rf`.
- Dependencies: includes `core.h` for `struct rtw89_dev`, channel/context enums, and `bool`.
- Integration role: this is the interface contract between the generic chip-ops implementation in `rtw8851b.c` and the large RFK implementation in `rtw8851b_rfk.c`.
- Risks: the header is thin, so behavioral contracts are implicit; callers must already know sequencing, locking, and TX-stop requirements from the implementation.
- Study notes: use this as the map of “externally relevant” RFK operations, then locate each symbol in `rtw8851b_rfk.c` for the actual procedure.
