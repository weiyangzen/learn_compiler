# Research: sources/bpf-next/drivers/net/dsa/mv88e6xxx/hwtstamp.c

Source group: `group-002371-8917afd17c1a`
Grouped report: `Docs/researches/groups/group-002371-8917afd17c1a_research.md`

## `sources/bpf-next/drivers/net/dsa/mv88e6xxx/hwtstamp.c`
- Purpose: implements hardware timestamp configuration and runtime RX/TX timestamp delivery for PTP frames.
- Important symbols: `mv88e6xxx_set_hwtstamp_config()` coordinates per-port enable/disable with global refcounted PTP enable; `mv88e6xxx_port_rxtstamp()` queues candidate RX skbs; `mv88e6xxx_txtstamp_work()` polls departure status and completes TX timestamps; `mv88e6xxx_hwtstamp_setup()` performs global switch-side PTP initialization.
- Integration: relies on `chip->info->ops->ptp_ops` for policy and register addresses, on AVB ops for register transport, and on the kernel PTP worker/timecounter infrastructure for deferred completion and timestamp conversion.
- Risks and study notes: TX supports only one in-flight timestamped skb per port (`MV88E6XXX_HWTSTAMP_TX_IN_PROGRESS`); RX logic drains queued frames around a single hardware timestamp slot, so unmatched queued packets are still delivered but lose hardware timestamps.
