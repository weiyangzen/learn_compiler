# Research: sources/bpf-next/drivers/net/ethernet/ti/am65-cpts.c

Source group: `group-002665-50a5d90eb45c`
Grouped report: `Docs/researches/groups/group-002665-50a5d90eb45c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/am65-cpts.c`
- Purpose: CPTS/PTP hardware clock driver for AM65/K3. It provides PHC operations, RX/TX packet timestamp matching, external timestamp capture, periodic outputs, PPS, ESTF timers for TAPRIO, and suspend/resume state save/restore.
- Important symbols/config:
  `struct am65_cpts` holds register base, ptp_clock state, event pools/lists, TX skb queue, PPS/GenF/EstF state, and suspend context.
  `am65_cpts_create()/release()` allocate and initialize the PHC. `am65_cpts_interrupt()` drains the event FIFO.
  Packet timestamp paths are `am65_cpts_prep_tx_timestamp()`, `am65_cpts_tx_timestamp()`, `am65_cpts_rx_timestamp()`, with matching performed by event-list scans keyed by message type/sequence/port.
  `am65_cpts_estf_enable()/disable()` expose the EST timer interface used by QoS TAPRIO.
- Dependencies/integration:
  Integrates with kernel PTP framework, CPTS IRQs, clock framework, and network stack SKB timestamp APIs. Consumed directly by NUSS and QoS code.
- Risks:
  Event matching is time-based and pool-limited (`AM65_CPTS_MAX_EVENTS`); under load, pool exhaustion or delayed matching can drop timestamps.
  Several operations rely on tight register write ordering under locks (`adjfine`, time reads, FIFO handling); races would be subtle.
  Suspend/resume restores both clock state and generator state, which is correctness-critical for PTP/EST continuity.
- Study notes:
  Understand three separate planes: PHC timekeeping, packet timestamp event matching, and generator/timer outputs. The TX path is deferred: xmit prepares metadata, completion queues skb, PTP worker matches it later.
