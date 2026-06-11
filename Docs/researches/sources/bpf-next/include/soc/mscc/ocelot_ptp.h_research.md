# Research: sources/bpf-next/include/soc/mscc/ocelot_ptp.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/mscc/ocelot_ptp.h`
- Purpose: public PTP/timestamping interface for the Ocelot switch driver.
- Important symbols: `OCELOT_MAX_PTP_ID`, `OCELOT_PTP_FIFO_SIZE`, pin configuration field macros like `PTP_PIN_CFG_*`, `PTP_CFG_*`, `PTP_PIN_ACTION_*`, and exported API functions such as `ocelot_ptp_gettime64`, `ocelot_ptp_adjfine`, `ocelot_ptp_enable`, `ocelot_init_timestamp`.
- Dependencies: explicit on `<linux/ptp_clock_kernel.h>` and `<soc/mscc/ocelot.h>` for `ptp_clock_info`, `ptp_clock_request`, and `struct ocelot`.
- Integration role: bridge between generic Linux PTP clock infrastructure and Ocelot-specific timestamp hardware.
- Risks: pin action values and clock-adjust bits are raw hardware encodings; correctness depends on paired implementation honoring domain/sync semantics and FIFO sizing.
- Study notes: this header is small and API-oriented; pair it with `ocelot_sys.h` PTP status/txstamp fields for the full picture.
