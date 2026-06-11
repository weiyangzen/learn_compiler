# Research: sources/bpf-next/drivers/net/wireless/rsi/rsi_common.h

Source group: `group-002910-b4b517340f8a`
Grouped report: `Docs/researches/groups/group-002910-b4b517340f8a_research.md`

## `sources/bpf-next/drivers/net/wireless/rsi/rsi_common.h`
- Purpose: shared inline utilities and public prototypes for the RSI driver core.
- Important symbols/config: event/thread helpers (`rsi_init_event`, `rsi_wait_event`, `rsi_set_event`, `rsi_reset_event`, `rsi_create_kthread`, `rsi_kill_thread`), firmware name `FIRMWARE_RSI9113`, queue fullness constants, and core function declarations.
- Integration role: glue header for transport/core/mac80211 layers. The event/thread helpers are used throughout the TX thread and SDIO/USB RX threads.
- Dependencies: needs `struct rsi_event`, `struct rsi_thread`, `struct rsi_common`, `struct rsi_hw` from included headers during compilation.
- Risks: `rsi_wait_event()` uses interruptible waits and overloads `timeout == 0` to mean forever; callers must follow that convention consistently.
- Study notes: small but central; it captures the driver’s homegrown thread/event model.
