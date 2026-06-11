# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/wlcore.h

Source group: `group-002918-f0ccc77e2b64`
Grouped report: `Docs/researches/groups/group-002918-f0ccc77e2b64_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/wlcore.h`
- Purpose: top-level public core header for `wlcore`. It defines hardware-operation callbacks, central device state (`struct wl1271`), partition/register abstractions, statistics, quirks, and exported core helpers.
- Important symbols/configuration:
  - `struct wlcore_ops`: chip-family abstraction layer for setup, boot, TX/RX descriptor handling, scan, keying, SmartConfig, DFS, etc.
  - `struct wl1271`: master driver state holding device handles, locks, firmware resources, queue/accounting state, links/vifs, work items, power/radio config, and hardware capability tables.
  - Resource/ABI constants: `WLCORE_MAX_TX_DESCRIPTORS`, `WLCORE_NUM_MAC_ADDRESSES`, `WLCORE_MAX_TXPWR`.
  - Partition/register enums: `enum wlcore_partitions`, `enum wlcore_registers`.
  - Quirk bits: `WLCORE_QUIRK_*`, including TX alignment, end-of-transaction, TKIP header space, AP zero session ID.
  - Interrupt/ELP constants: `INTR_TRIG_*`, `ELPCTRL_*`, `HW_ACCESS_ELP_CTRL_REG`.
- Dependencies:
  - Includes `wlcore_i.h` for many internal types/macros and references numerous mac80211/cfg80211/kernel types.
  - TX code in this subset relies heavily on `struct wl1271` fields such as queue counters, links, `aggr_buf`, `tx_frames`, `quirks`, and `ops`.
- Integration role:
  - This is the structural hub tying bus IO, firmware ABI, mac80211 integration, multi-role vif/link state, and family-specific hooks together.
  - TX, RX, scan, recovery, debugfs, and vendor-command code all route through this shared state.
- Risks:
  - `struct wl1271` is extremely stateful; correctness depends on many counters/bitmaps/work items remaining synchronized across interrupt, workqueue, PM, and recovery contexts.
  - Quirk flags materially change core behavior; missing or incorrect quirk assignment can break bus framing or protocol semantics.
  - Function-pointer coverage in `struct wlcore_ops` is broad; incomplete per-chip implementations can fail at runtime rather than compile time.
- Study notes:
  - For this subset, focus on fields directly consumed by TX: queue counters, `tx_frames*`, `links`, `session_ids`, `flags`, `quirks`, `target_mem_map`, `tx_res_if`, `freezable_wq`, and PM/work structures.
  - `wlcore.h` shows the separation between generic core logic and chip-family overrides.
