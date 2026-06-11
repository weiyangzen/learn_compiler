# Research: sources/bpf-next/drivers/ptp/ptp_netc.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_netc.c`
- Purpose: PCI PTP timer driver for NXP NETC V4 hardware, supporting base clock operations plus PPS, periodic outputs, external timestamping, and per-output loopback.
- Important symbols/config: large NETC register map, `struct netc_timer`, periodic pulse state `struct netc_pp`, fixed-point `period` representation (high 32 bits integral ns, low 32 bits fractional), and hardware limits such as `NETC_TMR_FIPER_NUM=3`, `NETC_TMR_ALARM_NUM=2`.
- Dependencies: PCI/MSI-X, NETC global MMIO helpers, DT clock discovery from the PCI device node, PTP core event APIs, and generic helpers like `adjust_by_scaled_ppm()`.
- Integration role: `netc_timer_probe()` sets up PCI BAR access, revision-specific alarm count, clock-source selection, IRQs, timer initialization, and PHC registration; ISR converts timer alarms/PPS/ETTS events into `ptp_clock_event()` calls.
- Risks: many operations temporarily disable/re-enable FIPER state to preserve coherence during time/period changes; period validation is tightly tied to current `clk_freq` and prescaler; only one PPS channel can be reserved at a time; rev `4.1` reduces available alarms and constrains feature concurrency.
- Study notes: the driver separates three timing domains cleanly: base time (`CNT`/`OFF`), periodic pulse generation (`ALARM` + `FIPER`), and capture (`ETTS`); `netc_timer_adjust_period()` is the key path for frequency correction because it updates both integral and fractional timer period components.
