# Research: sources/bpf-next/drivers/net/ethernet/intel/igb/igb_ptp.c

Source group: `group-002515-f4fa8c11772b`
Grouped report: `Docs/researches/groups/group-002515-f4fa8c11772b_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/igb/igb_ptp.c`
- Purpose: Precision Time Protocol support for `igb` MAC variants. It exposes a PHC via `ptp_clock_register`, converts NIC `SYSTIM` values into kernel timestamps, configures RX/TX packet timestamping, and manages SDP pins for external timestamp/perout features.
- Important symbols/config: `IGB_SYSTIM_OVERFLOW_PERIOD` schedules periodic `timecounter` refresh for narrow hardware clocks; `IGB_PTP_TX_TIMEOUT` guards stuck TX timestamps; `igb_ptp_read_82576/82580`, `igb_ptp_read_i210`, `igb_ptp_adjfine_*`, `igb_ptp_adjtime_*`, `igb_ptp_gettimex_*`, `igb_ptp_settime_*` are the per-MAC PHC backends; `igb_ptp_feature_enable_82580/i210` programs external timestamp and periodic output requests.
- Dependencies/integration role: tightly coupled to `struct igb_adapter`, e1000 register accessors (`rd32`/`wr32`), Linux PTP/timecounter APIs, SKB hw timestamp plumbing, and link-speed-specific latency compensation for `i210/i211`. `igb_ptp_reset()` replays configuration after device reset.
- Risks/study notes: behavior is highly MAC-type-specific; register read order matters because timestamp reads latch on the lowest register; overflow handling is essential on 40/45-bit clocks; TX/RX hang recovery clears latched timestamp registers to unblock future events; perout setup includes phase alignment logic based on current pin level.
