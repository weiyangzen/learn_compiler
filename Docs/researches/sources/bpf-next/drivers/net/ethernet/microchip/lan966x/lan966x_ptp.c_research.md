# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ptp.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_ptp.c`
- Purpose: PTP clock/timestamp support, including PHC registration, RX/TX hardware timestamp control, VCAP trap installation for PTP traffic, and IRQ-driven timestamp delivery.
- Important symbols: fixed-point adjustment constants `LAN966X_1PPM_FORMAT`/`LAN966X_1PPB_FORMAT`, trap rule IDs `LAN966X_VCAP_*`, timestamp queue limit `LAN966X_MAX_PTP_ID`, clock ops (`lan966x_ptp_adjfine`, `*_settime64`, `*_gettime64`, `*_adjtime`), and IRQ handlers `lan966x_ptp_irq_handler()` / `lan966x_ptp_ext_irq_handler()`.
- Dependencies/configuration: Linux PTP core, `ptp_classify_raw()`/`ptp_parse_header()`, `vcap_*` rule APIs, per-port skb queues, spinlocks/mutexes in `struct lan966x`, and PTP register groups in `lan966x_regs.h`.
- Integration role: exposes LAN966X as one or more PHCs, stores user `hwtstamp_config`, traps selected PTP frames to CPU, and converts hardware FIFO timestamps into skb TX/RX timestamps consumed by the net stack.
- Risks/study notes: TX timestamp bookkeeping is fragile because request path increments `port->ts_id`, `txtstamp_release()` decrements it, while the IRQ completion path only decrements the global skb count; trap add/delete reuses shared VCAP rules by editing ingress-port masks; several time conversions rely on hardware-specific wrap/negative encodings (`0x3FFFFFF0` pattern) that merit cross-checking against the hardware spec.
