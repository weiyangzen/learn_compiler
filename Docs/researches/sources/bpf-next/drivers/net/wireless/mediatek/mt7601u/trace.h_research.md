# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/trace.h

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/trace.h`
- Purpose: ftrace/tracepoint schema for register access, USB URBs, MCU messaging, RF/BBP ops, RX/TX paths, and calibration events.
- Important symbols: reusable event classes `dev_reg_evtu`, `dev_rf_reg_evt`, `dev_bbp_reg_evt`, and concrete events such as `mt_mcu_msg_send`, `mt_submit_urb`, `mt_rx`, `mt_tx`, `freq_cal_offset`.
- Dependencies/integration: reaches into `struct mt7601u_dev`, `struct mt7601u_rxwi`, and `struct mt76_txwi`; called broadly from `usb.c`, `mcu.c`, `phy.c`, and `tx.c`.
- Risks: tracepoints dereference live packet/register structures, so callers must ensure pointers/reference lifetimes are valid at trace time; the tracing surface is rich enough to reconstruct protocol flow during driver bring-up.
