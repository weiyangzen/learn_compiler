# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_ptp.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_ptp.c`
- Purpose: PTP clock/timestamp implementation for Sparx5, including PHC registration, hardware time read/write/adjust, RX/TX timestamp handling, and timestamp classification for outgoing packets.
- Important symbols: `sparx5_ptp_hwtstamp_set/get()`, `sparx5_ptp_txtstamp_request/release()`, `sparx5_ptp_irq_handler()`, `sparx5_ptp_gettime64()/settime64()/adjtime()/adjfine()`, and helpers computing nominal TOD increment / 1ppm adjustment from `coreclock`.
- Dependencies: Linux PTP stack, packet PTP classifier/parser, rewrite/timestamp registers, per-port SKB queues, and netdev TX path cooperation from `sparx5_packet.c`.
- Integration role: enables hardware timestamp offload for ports and exposes multiple PHCs (`SPARX5_PHC_COUNT`); TX path writes timestamp metadata into IFH and later matches hardware completions back to queued SKBs.
- Risks: bridge-member ports reject PTP enablement due to duplicate-forwarding concerns; TX timestamp bookkeeping uses shared counters/IDs and assumes in-order enough cleanup; `sparx5_ptp_txtstamp_release()` decrements `port->ts_id`, which is simple but fragile if reuse/order assumptions change.
- Study notes: RX timestamp reconstruction combines a live PHC read with a partial hardware timestamp; negative nanosecond encoding is handled explicitly in `gettime64`; PHC nominal increment programming toggles `PTP_CLKCFG_DIS` around writes.
