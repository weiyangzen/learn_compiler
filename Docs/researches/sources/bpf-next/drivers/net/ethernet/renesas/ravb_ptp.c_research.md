# Research: sources/bpf-next/drivers/net/ethernet/renesas/ravb_ptp.c

Source group: `group-002632-43f18eb6d292`
Grouped report: `Docs/researches/groups/group-002632-43f18eb6d292_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/ravb_ptp.c`
- Purpose: PTP clock implementation layered on the RAVB gPTP hardware block.
- Important symbols: low-level request helper `ravb_ptp_tcr_request()`; locked time helpers `ravb_ptp_time_read()`, `ravb_ptp_time_write()`, `ravb_ptp_update_compare()`; `ptp_clock_info` ops `ravb_ptp_adjfine()`, `ravb_ptp_adjtime()`, `ravb_ptp_gettime64()`, `ravb_ptp_settime64()`, `ravb_ptp_enable()`; event handling `ravb_ptp_interrupt()`; lifecycle `ravb_ptp_init()` / `ravb_ptp_stop()`.
- Dependencies/configuration: uses MMIO helpers from `ravb.h`, Linux PTP core, and the driver spinlock discipline. It supports one external timestamp input and one periodic output.
- Integration role: invoked from `ravb_main.c` during open/close, interrupt handling, and timestamp capability reporting. TX timestamp completion in `ravb_main.c` pairs with this timebase.
- Risks/study notes: many helpers require the caller to hold `priv->lock`; violating that contract would race multi-register timer operations. `ravb_ptp_init()` registers a PTP clock without visible `IS_ERR()` handling, so error propagation is weak compared with the rest of the driver. The compare-update logic has an explicit wraparound workaround worth remembering when debugging missed periodic events.
