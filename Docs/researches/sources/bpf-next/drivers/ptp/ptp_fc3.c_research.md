# Research: sources/bpf-next/drivers/ptp/ptp_fc3.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_fc3.c`
Purpose: PHC driver for Renesas/IDT FemtoClock3 devices, combining a software timecounter with TDC-based external phase measurement and LPF-based phase/frequency control.

Important symbols/configuration: module param `firmware`; `struct idtfc3` holds regmap, hardware-derived timing parameters, and software timecounter state; `idtfc3_caps` advertises one perout and one EXTS channel with `PTP_EXT_OFFSET` support.

Dependencies: depends on `rsmu` MFD/regmap, `idtRC38xxx_reg.h`, firmware loading, `ptp_private.h`, and PTP core worker/event support.

Integration role: firmware initializes hardware, then the driver calibrates/configures TDC/LPF, registers one PHC, periodically advances its software timecounter via `do_aux_work`, and emits `PTP_CLOCK_EXTOFF` events from continuous TDC measurements.

Risks: the authoritative time is partly software-maintained (`ns`, `last_counter`) rather than purely read from hardware; correctness depends on periodic worker execution and counter-wrap math. Firmware parse/write is again a strong trust boundary.

Study notes: understand the three subsystems separately: timecounter (`idtfc3_timecounter_*`), control words (`_adjphase/_adjfine`), and TDC event path (`get_tdc_meas_continuous()`).
