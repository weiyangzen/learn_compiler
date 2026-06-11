# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/main.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/main.c`
- Common core bootstrap and mac80211 registration for the CW1200 driver family.
- Defines static rate tables, band/channel tables, TTL values, and the `ieee80211_ops` vector that dispatches into `sta.c`, `scan.c`, PM, and TX/RX logic.
- `cw1200_init_common()` allocates `ieee80211_hw`, initializes `cw1200_common`, workqueues, timers, queues, waitqueues, WSM buffers, HT/rate capabilities, and wiphy limits. `cw1200_core_probe()` then attaches transport hooks, starts BH, loads firmware, waits for startup, sets operational mode, and registers hardware.
- Depends heavily on mac80211/cfg80211 plus internal modules `txrx`, `hwbus`, `fwio`, `hwio`, `bh`, `sta`, `scan`, `debug`, and `pm`.
- Integration role: this is the shared “core driver” entry point used by both SDIO and SPI frontends.
- Risks/study notes: firmware startup is gated by a 3-second wait on `wsm_startup_done`. The DPLL lookup table in `cw1200_dpll_from_clk()` is transport-agnostic but critical for bring-up.
