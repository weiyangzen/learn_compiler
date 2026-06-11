# Research: sources/bpf-next/drivers/net/wireless/ath/carl9170/debug.h

Source group: `group-002765-ef76bcabe055`
Grouped report: `Docs/researches/groups/group-002765-ef76bcabe055_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/carl9170/debug.h`
- Purpose: shared debug/statistics definitions backing `debug.c`.
- `struct hw_stat_reg_entry` pairs register addresses with printable names. Static arrays like `hw_rx_tally_regs`, `hw_phy_errors_regs`, `hw_tx_tally_regs`, `hw_wlan_queue_regs`, `hw_ampdu_info_regs`, and `hw_pta_queue_regs` define the hardware counters and register groups that debugfs reads.
- `struct ath_stats` stores cumulative and per-sample values. `DEFINE_TALLY` creates both `*_sum` and `*_counter` arrays; `DEFINE_STAT` creates snapshot-only arrays.
- `struct carl9170_debug` carries `stats`, a fixed-size register readback ring (`CARL9170_DEBUG_RING_SIZE` = 64), head/tail indices, a `ring_lock`, and a delayed work item.
- Dependencies: register names from `hw.h`, firmware descriptor/command types from `fwdesc.h` and `fwcmd.h`, and regulatory types from `../regd.h`.
- Study note: this header is the contract between debugfs formatting code and the driver’s per-device debug state. It also reveals which hardware MIB-style counters the driver considers worth tracking.
