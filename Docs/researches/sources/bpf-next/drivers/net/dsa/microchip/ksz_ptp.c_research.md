# Research: sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp.c

Source group: `group-002368-79217ac5eda6`
Grouped report: `Docs/researches/groups/group-002368-79217ac5eda6_research.md`

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp.c`
Implements hardware timestamping and PTP clock support for capable KSZ/LAN parts, including PHC registration, timestamp reconstruction, per-port TX/RX timestamp enablement, nested PTP IRQ handling, and periodic output via the trigger unit.

Important symbols/configuration:
- Clock constants: `KSZ_PTP_INC_NS`, `KSZ_MAX_DRIFT_CORR`, `KSZ_MAX_PULSE_WIDTH`, `KSZ_PTP_INT_START`.
- PHC operations: `ksz_ptp_gettime`, `ksz_ptp_settime`, `ksz_ptp_adjfine`, `ksz_ptp_adjtime`, `ksz_ptp_enable`, `ksz_ptp_do_aux_work`, `ksz_ptp_verify_pin`.
- Timestamp data path: `ksz_port_txtstamp`, `ksz_port_rxtstamp`, `ksz_port_deferred_xmit`, `ksz_tstamp_reconstruct`, `ksz_ptp_txtstamp_skb`.
- Trigger/perout path: `ksz_ptp_enable_perout`, `ksz_ptp_configure_perout`, `ksz_ptp_tou_reset/start`, `ksz_ptp_restart_perout`.
- IRQ path: `ksz_ptp_irq_setup/free`, `ksz_ptp_irq_thread_fn`, `ksz_ptp_msg_thread_fn`, custom PTP IRQ chip/domain helpers.
- `ksz_ptp_clock_register` sets P2P transparent-clock related bits and registers the PHC.

Dependencies/integration:
- Uses the common device model, port state, and reg accessors from `ksz_common.h`.
- Depends on `ksz_ptp_reg.h` bit definitions and the shared skb control block helpers/types from code not shown.
- Integrated by `ksz_common.c` during setup/teardown and exposed via DSA timestamping hooks.

Risks:
- Timestamp reconstruction uses partial hardware timestamps plus a periodically refreshed software shadow of clock time; correctness depends on bounded skew and prompt auxiliary work.
- TX timestamp delivery relies on deferred transmit plus IRQ/completion timing; missed IRQs or long latency can drop timestamps.
- Perout mode is single-mode stateful hardware (`tou_mode`), so concurrent feature use is intentionally limited.

Study notes:
- Separate three concerns when reading: PHC control, packet timestamping, and trigger/perout.
- The code assumes only P2P mode is presently supported and configures message handling accordingly.
