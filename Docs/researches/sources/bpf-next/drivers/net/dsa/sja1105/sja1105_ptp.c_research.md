# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ptp.c

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_ptp.c`
Purpose: implements hardware timestamping and PHC support: RX/TX timestamp delivery, PTP clock read/set/step/frequency adjustment, external timestamp polling, and PTP_CLK pin perout/extts control.

Important symbols/configuration: `SJA1105_MAX_ADJ_PPB`, `SJA1105_CC_MULT_*` define the frequency-adjust scaling; `sja1105et_ptp_cmd_packing` and `sja1105pqrs_ptp_cmd_packing` encode PTP control registers; `sja1105_ptp_commit` sends/reads control words; `sja1105_tstamp_reconstruct` rebuilds full timestamps from partial MAC timestamps on older chips; `sja1105_ptpegr_ts_poll` polls egress timestamp registers; `__sja1105_ptp_gettimex`, `__sja1105_ptp_settime`, `__sja1105_ptp_adjtime` are the core locked helpers; `sja1105_ptp_clock_register` populates `ptp_clock_info` and initializes queues/timer.

Dependencies: uses SPI register helpers, Linux PTP core, DSA skb timestamp hooks, TAS synchronization hooks (`sja1105_tas_clockstep`, `sja1105_tas_adjfreq`), and per-chip behavior from `priv->info` (`ptp_ts_bits`, `ptpegr_ts_bytes`, RX/TX timestamp callbacks).

Integration role: supplies DSA `get_ts_info`, `port_{rx,tx}tstamp`, and hwtstamp get/set hooks via `sja1105_main.c`, and cooperates with management-route TX and SJA1110 meta timestamp handling.

Risks: older chips expose only partial MAC timestamps, so reconstruction must happen within one wrap window. EXTS polling is lossy by design because hardware has no FIFO and the code polls at a low fixed cadence. PTP clock mode must be switched correctly between set/add before writing `PTPCLKVAL`. There are separate timestamp paths for SJA1105 and SJA1110, increasing behavioral split.

Study notes: distinguish synchronous TX timestamping on SJA1105 (`sja1105_ptp_txtstamp_skb`) from SJA1110’s meta-frame-based asynchronous completion (`sja1110_process_meta_tstamp`). The comments around EXTS and partial timestamp reconstruction are especially informative.
