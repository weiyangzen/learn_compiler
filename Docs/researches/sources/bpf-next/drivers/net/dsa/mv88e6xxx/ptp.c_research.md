# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/ptp.c

Source group: `group-002372-3662a40d7cab`
Grouped report: `Docs/researches/groups/group-002372-3662a40d7cab_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/ptp.c`
- **Purpose:** PTP/TAI support: cyclecounter/timecounter setup, PHC registration, fine/time adjustment, overflow maintenance, and external timestamp event capture.
- **Key symbols:** `mv88e6xxx_cc_coeffs` describes timestamp period scaling; `mv88e6xxx_cc_coeff_get()` reads hardware clock period and selects 4/8/10 ns conversion; `mv88e6xxx_ptp_setup/free()` own PHC lifecycle; `mv88e6352_tai_event_work()` polls and emits `PTP_CLOCK_EXTTS` events.
- **Dependencies/integration:** Heavy use of `chip->info->ops->ptp_ops`, `avb_ops`, and `gpio_ops`; integrates with Linux `cyclecounter`, `timecounter`, `ptp_clock_info`, delayed work, and DSA upstream-port discovery for PTP CPU-port routing.
- **Risks:** Timekeeping depends on periodic overflow work for a 32-bit hardware counter; event capture is polling-based, so missed events are explicitly possible; register lock discipline matters because callbacks read/update timecounter state under `mv88e6xxx_reg_lock()`.
- **Study notes:** Split the file into three layers: raw TAI read/write, Linux PHC callbacks, then per-family ops tables (`mv88e6165_ptp_ops`, `mv88e6352_ptp_ops`, `mv88e6390_ptp_ops`).
