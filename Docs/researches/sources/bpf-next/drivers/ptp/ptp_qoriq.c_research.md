# Research: sources/bpf-next/drivers/ptp/ptp_qoriq.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_qoriq.c`
- Purpose: Freescale/NXP QorIQ/eTSEC/FM/DPAA2/ENETC PTP timer driver, including generic initialization helpers exported for reuse.
- Important symbols/config: counter/alarm/fiper access helpers, `extts_clean_up()`, shared ISR `ptp_qoriq_isr()`, auto-configuration path based on reference clock (`ptp_qoriq_auto_config()`), and support flags for eTSEC layout, ETTS FIFO, and third FIPER channel.
- Dependencies: platform device/OF, clock framework, PTP core, SoC-specific register definitions from `linux/fsl/ptp_qoriq.h`, IRQ handling, and endianness-specific MMIO ops.
- Integration role: `ptp_qoriq_init()` is both the local probe backend and an exported helper for other QorIQ-family drivers; it sets timing parameters, register layout, initial time, FIPER/alarm programming, and PHC registration.
- Risks: time adjustment path differs for LS1021A/eTSEC (`tmr_cnt` write) versus others (`tmroff` write); automatic configuration assumes reference clock >100 MHz and chooses a nominal frequency factor of 1 GHz; probe uses manual `request_resource`/`ioremap`/`free_irq`, so teardown ordering matters.
- Study notes: the timing model is “raw counter + offset”; `set_alarm()` and `set_fipers()` are re-run after time changes to keep PPS alignment intact.
