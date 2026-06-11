# Research: sources/bpf-next/drivers/net/phy/mscc/mscc_ptp.c

Source group: `group-002698-56595c8780e7`
Grouped report: `Docs/researches/groups/group-002698-56595c8780e7_research.md`

## `sources/bpf-next/drivers/net/phy/mscc/mscc_ptp.c`
- Purpose: implements hardware timestamping and PHC support for VSC8572/74/75/8582/8584. It configures the 1588 engines, manages ingress/egress flow analyzers, reads/writes the local time counter, matches TX timestamp FIFO entries back to skbs, and exposes a `mii_timestamper` plus `ptp_clock`.
- Important symbols: `vsc85xx_ts_read_csr()` / `vsc85xx_ts_write_csr()` access 1588 CSRs via the shared base PHY; `__vsc8584_init_ptp()` performs hardware init; `vsc85xx_hwtstamp_set()` reconfigures analyzer pipelines based on requested RX/TX modes; `vsc85xx_get_tx_ts()` / `vsc85xx_dequeue_skb()` drain the egress timestamp FIFO; `__vsc85xx_gettime()` / `__vsc85xx_settime()` operate the PHC through the load/save GPIO handshake.
- Dependencies: phylib shared-package state, PTP clock core, skb timestamp APIs, GPIO descriptor API for the shared load/save pin, IP/UDP/PTP parsing helpers, and the register definitions in `mscc_ptp.h`.
- Integration role: `mscc_main.c` calls `vsc8584_ptp_probe_once()`, `vsc8584_ptp_probe()`, `vsc8584_ptp_init()`, and routes interrupts into `vsc8584_handle_ts_interrupt()`. It also exports `vsc85xx_link_change_notify()` so the main driver can refresh latency compensation on link changes.
- Risks: RX timestamps only carry nanoseconds in-frame and reconstruct seconds from current PHC time, so boundary conditions around second rollover matter; TX matching depends on a 16-byte signature and queue rotation, which can degrade under FIFO overflow or unusual packet ordering; shared base-PHY and shared GPIO access mean cross-port races are possible without the existing locks.
- Study notes: the hardware pipeline is comparator-based: ETH/IP/PTP analyzers feed per-flow actions. The distinction between base-port and paired-port engines (`*_0` vs `*_1`) is fundamental because two PHYs share one 1588 processor.
