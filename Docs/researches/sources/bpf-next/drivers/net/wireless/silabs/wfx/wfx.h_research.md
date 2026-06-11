# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/wfx.h

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/wfx.h`
- Declares the main WFX driver state: `struct wfx_dev` for device-wide bus/firmware/queue state and `struct wfx_vif` for per-interface scan/ROC/queue context.
- Important fields are the bus hooks (`hwbus_ops`, `hwbus_priv`), HIF command/indication state, TX pending queues and locks, RX/TX stats locks, and the per-VIF work/completion objects for scan and power-management coordination.
- Includes most of the driver’s internal subsystem headers (`bh.h`, `data_tx.h`, `main.h`, `queue.h`, `hif_tx.h`) and mac80211/kernel synchronization primitives, so it functions as the central private header.
- Inline helpers implement driver-specific conversions and iteration: `wvif_to_vif()`, `wdev_to_wvif()`, `wvif_iterate()`, `wvif_count()`, plus utility helpers `memreverse()` and `memzcmp()`.
- Integration role: this is the type boundary shared by the WFX bus, BH, queue, and mac80211-facing code.
- Risks/study notes: `wdev_to_wvif()` explicitly hardens the array lookup with `array_index_nospec()`, which is worth noting as a Spectre mitigation. `memzcmp()` is a specialized “all bytes equal to zero?” helper, not a general comparator.
