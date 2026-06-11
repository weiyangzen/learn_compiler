# Research: sources/bpf-next/drivers/net/fddi/skfp/fplustm.c

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/fplustm.c`
- Purpose/integration: FORMAC+ tag-mode MAC driver core: initializes buffer RAM/FIFOs, claim/beacon frames, multicast CAM, RX/TX queues, ring-up/down behavior, MAC counters, and MAC interrupt handling.
- Important symbols/deps: `init_fplus()`/`init_mac()` program FORMAC registers and BMUs; `smt_split_up_fifo()` derives FIFO layout from receive descriptor counts and ESS sync-traffic mode; `mac2_irq()`/`mac3_irq()` translate hardware status to RMT events and counters; `build_claim_beacon()`/`directed_beacon()` write special frames into FORMAC RAM with `write_mdr()`.
- Risks/study notes: this file is dense with hardware errata workarounds (`CHECK_NPP`, TVX/TMAX fixes, receive threshold comments) and byte-order assumptions (`AIX_REVERSE`, `le32_to_cpu`); FIFO repartition and reinit are destructive and tied to ESS payload state; multicast handling uses a small fixed CAM table and canonical-vs-physical address conversion is easy to misuse.
